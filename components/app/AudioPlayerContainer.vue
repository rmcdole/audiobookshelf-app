<template>
  <div>
    <app-audio-player ref="audioPlayer" :bookmarks="bookmarks" :sleep-timer-running="isSleepTimerRunning" :sleep-time-remaining="sleepTimeRemaining" :serverLibraryItemId="serverLibraryItemId" @selectPlaybackSpeed="showPlaybackSpeedModal = true" @updateTime="(t) => (currentTime = t)" @showSleepTimer="showSleepTimer" @showBookmarks="showBookmarks" />

    <modals-playback-speed-modal v-model="showPlaybackSpeedModal" :playback-rate.sync="playbackSpeed" @update:playbackRate="updatePlaybackSpeed" @change="changePlaybackSpeed" />
    <modals-sleep-timer-modal v-model="showSleepTimerModal" :current-time="sleepTimeRemaining" :sleep-timer-running="isSleepTimerRunning" :current-end-of-chapter-time="currentEndOfChapterTime" :is-auto="isAutoSleepTimer" @change="selectSleepTimeout" @cancel="cancelSleepTimer" @increase="increaseSleepTimer" @decrease="decreaseSleepTimer" />
    <modals-bookmarks-modal v-model="showBookmarksModal" :bookmarks="bookmarks" :current-time="currentTime" :library-item-id="serverLibraryItemId" :playback-rate="playbackSpeed" @select="selectBookmark" />
  </div>
</template>

<script>
import { AbsAudioPlayer, AbsLogger } from '@/plugins/capacitor'
import { Dialog } from '@capacitor/dialog'
import CellularPermissionHelpers from '@/mixins/cellularPermissionHelpers'

export default {
  data() {
    return {
      isReady: false,
      settingsLoaded: false,
      audioPlayerReady: false,
      stream: null,
      download: null,
      showPlaybackSpeedModal: false,
      showBookmarksModal: false,
      showSleepTimerModal: false,
      playbackSpeed: 1,
      currentTime: 0,
      isSleepTimerRunning: false,
      sleepTimerEndTime: 0,
      sleepTimeRemaining: 0,
      isAutoSleepTimer: false,
      onLocalMediaProgressUpdateListener: null,
      onSleepTimerEndedListener: null,
      onSleepTimerSetListener: null,
      onMediaPlayerChangedListener: null,
      sleepInterval: null,
      currentEndOfChapterTime: 0,
      serverLibraryItemId: null,
      serverEpisodeId: null,
      openedOnLaunch: false,
      lostFocusAt: 0,
      launch: null,
      openFromPhoneDone: null
    }
  },
  mixins: [CellularPermissionHelpers],
  computed: {
    bookmarks() {
      if (!this.serverLibraryItemId) return []
      return this.$store.getters['user/getUserBookmarksForItem'](this.serverLibraryItemId)
    },
    isIos() {
      return this.$platform === 'ios'
    },
    currentPlaybackSession() {
      return this.$store.state.currentPlaybackSession
    }
  },
  watch: {
    currentPlaybackSession(session) {
      this.rememberPlayerItem(session)
    }
  },
  methods: {
    showBookmarks() {
      this.showBookmarksModal = true
    },
    selectBookmark(bookmark) {
      this.showBookmarksModal = false
      if (!bookmark || isNaN(bookmark.time)) return
      const bookmarkTime = Number(bookmark.time)
      if (this.$refs.audioPlayer) {
        this.$refs.audioPlayer.seek(bookmarkTime)
      }
    },
    onSleepTimerEnded({ value: currentPosition }) {
      this.isSleepTimerRunning = false
      if (currentPosition) {
        console.log('Sleep Timer Ended Current Position: ' + currentPosition)
      }
    },
    onSleepTimerSet(payload) {
      const { value: sleepTimeRemaining, isAuto } = payload
      console.log('SLEEP TIMER SET', JSON.stringify(payload))
      if (sleepTimeRemaining === 0) {
        console.log('Sleep timer canceled')
        this.isSleepTimerRunning = false
      } else {
        this.isSleepTimerRunning = true
      }

      this.isAutoSleepTimer = !!isAuto
      this.sleepTimeRemaining = sleepTimeRemaining
    },
    showSleepTimer() {
      if (this.$refs.audioPlayer && this.$refs.audioPlayer.currentChapter) {
        this.currentEndOfChapterTime = Math.floor(this.$refs.audioPlayer.currentChapter.end)
      } else {
        this.currentEndOfChapterTime = 0
      }
      this.showSleepTimerModal = true
    },
    async selectSleepTimeout({ time, isChapterTime }) {
      console.log('Setting sleep timer', time, isChapterTime)
      var res = await AbsAudioPlayer.setSleepTimer({ time: String(time), isChapterTime })
      if (!res.success) {
        return this.$toast.error('Sleep timer did not set, invalid time')
      }
    },
    increaseSleepTimer() {
      // Default time to increase = 5 min
      AbsAudioPlayer.increaseSleepTime({ time: '300000' })
    },
    decreaseSleepTimer() {
      AbsAudioPlayer.decreaseSleepTime({ time: '300000' })
    },
    async cancelSleepTimer() {
      console.log('Canceling sleep timer')
      await AbsAudioPlayer.cancelSleepTimer()
    },
    streamClosed() {
      console.log('Stream Closed')
    },
    streamProgress(data) {
      if (!data.numSegments) return
      const chunks = data.chunks
      if (this.$refs.audioPlayer) {
        this.$refs.audioPlayer.setChunksReady(chunks, data.numSegments)
      }
    },
    streamReady() {
      console.log('[StreamContainer] Stream Ready')
      if (this.$refs.audioPlayer) {
        this.$refs.audioPlayer.setStreamReady()
      }
    },
    streamReset({ streamId, startTime }) {
      console.log('received stream reset', streamId, startTime)
      if (this.$refs.audioPlayer) {
        if (this.stream && this.stream.id === streamId) {
          this.$refs.audioPlayer.resetStream(startTime)
        }
      }
    },
    updatePlaybackSpeed(speed) {
      if (this.$refs.audioPlayer) {
        console.log(`[AudioPlayerContainer] Update Playback Speed: ${speed}`)
        this.$refs.audioPlayer.setPlaybackSpeed(speed)
      }
    },
    changePlaybackSpeed(speed) {
      console.log(`[AudioPlayerContainer] Change Playback Speed: ${speed}`)
      this.$store.dispatch('user/updateUserSettings', { playbackRate: speed })
    },
    settingsUpdated(settings) {
      console.log(`[AudioPlayerContainer] Settings Update | PlaybackRate: ${settings.playbackRate}`)
      this.playbackSpeed = settings.playbackRate
      if (this.$refs.audioPlayer && this.$refs.audioPlayer.currentPlaybackRate !== settings.playbackRate) {
        console.log(`[AudioPlayerContainer] PlaybackRate Updated: ${this.playbackSpeed}`)
        this.$refs.audioPlayer.setPlaybackSpeed(this.playbackSpeed)
      }

      // Settings have been loaded (at least once, so it's safe to kickoff onReady)
      if (!this.settingsLoaded) {
        this.settingsLoaded = true
        this.notifyOnReady()
      }
    },
    closeStreamOnly() {
      // If user logs out or disconnects from server and not playing local
      if (this.$refs.audioPlayer && !this.$refs.audioPlayer.isLocalPlayMethod) {
        this.$refs.audioPlayer.closePlayback()
      }
    },
    castLocalItem() {
      if (!this.serverLibraryItemId) {
        this.$toast.error(`Cannot cast locally downloaded media`)
      } else {
        // Change to server library item
        this.playServerLibraryItemAndCast(this.serverLibraryItemId, this.serverEpisodeId)
      }
    },
    playServerLibraryItemAndCast(libraryItemId, episodeId) {
      var playbackRate = 1
      if (this.$refs.audioPlayer) {
        playbackRate = this.$refs.audioPlayer.currentPlaybackRate || 1
      }
      AbsAudioPlayer.prepareLibraryItem({ libraryItemId, episodeId, playWhenReady: false, playbackRate })
        .then((data) => {
          if (data.error) {
            const errorMsg = data.error || 'Failed to play'
            this.$toast.error(errorMsg)
          } else {
            console.log('Library item play response', JSON.stringify(data))
            AbsAudioPlayer.requestSession()
          }
        })
        .catch((error) => {
          console.error('Failed', error)
          this.$toast.error('Failed to play')
        })
    },
    async playLibraryItem(payload) {
      await AbsLogger.info({ tag: 'AudioPlayerContainer', message: `playLibraryItem: Received play request for library item ${payload.libraryItemId} ${payload.episodeId ? `episode ${payload.episodeId}` : ''}` })
      const libraryItemId = payload.libraryItemId
      const episodeId = payload.episodeId
      const startTime = payload.startTime
      const startWhenReady = !payload.paused

      const isLocal = libraryItemId.startsWith('local')
      if (!isLocal && !this.$store.state.user.user) {
        // MediaServer fork: play pressed on the saved home screen while the app is still signing in - wait for it
        await this.$store.dispatch('waitForStartupSignIn')
      }
      if (!isLocal) {
        const hasPermission = await this.checkCellularPermission('streaming')
        if (!hasPermission) {
          this.$store.commit('setPlayerDoneStartingPlayback')
          return
        }
      }

      // When playing local library item and can also play this item from the server
      //   then store the server library item id so it can be used if a cast is made
      const serverLibraryItemId = payload.serverLibraryItemId || null
      const serverEpisodeId = payload.serverEpisodeId || null

      if (isLocal && this.$store.state.isCasting) {
        const { value } = await Dialog.confirm({
          title: 'Warning',
          message: `Cannot cast downloaded media items. Confirm to close cast and play on your device.`
        })
        if (!value) {
          this.$store.commit('setPlayerDoneStartingPlayback')
          return
        }
      }

      // if already playing this item then jump to start time
      if (this.$store.getters['getIsMediaStreaming'](libraryItemId, episodeId)) {
        console.log('Already streaming item', startTime)
        if (startTime !== undefined && startTime !== null) {
          // seek to start time
          AbsAudioPlayer.seek({ value: startTime })
        } else if (this.$refs.audioPlayer && startWhenReady) {
          // (a paused request - "open my current book" - only shows it, it doesn't start it)
          this.$refs.audioPlayer.play()
        }
        this.$store.commit('setPlayerDoneStartingPlayback')
        return
      }

      this.serverLibraryItemId = null
      this.serverEpisodeId = null

      let playbackRate = 1
      if (this.$refs.audioPlayer) {
        playbackRate = this.$refs.audioPlayer.currentPlaybackRate || 1
      }

      console.log('Called playLibraryItem', libraryItemId)
      const preparePayload = { libraryItemId, episodeId, playWhenReady: startWhenReady, playbackRate }
      if (startTime !== undefined && startTime !== null) preparePayload.startTime = startTime
      AbsAudioPlayer.prepareLibraryItem(preparePayload)
        .then((data) => {
          if (data.error) {
            const errorMsg = data.error || 'Failed to play'
            this.$toast.error(errorMsg)
          } else {
            console.log('Library item play response', JSON.stringify(data))
            if (!libraryItemId.startsWith('local')) {
              this.serverLibraryItemId = libraryItemId
            } else {
              this.serverLibraryItemId = serverLibraryItemId
            }
            if (episodeId && !episodeId.startsWith('local')) {
              this.serverEpisodeId = episodeId
            } else {
              this.serverEpisodeId = serverEpisodeId
            }
          }
        })
        .catch((error) => {
          console.error('Failed', error)
          this.$toast.error('Failed to play')
        })
        .finally(() => {
          this.$store.commit('setPlayerDoneStartingPlayback')
        })
    },
    pauseItem() {
      if (this.$refs.audioPlayer && this.$refs.audioPlayer.isPlaying) {
        this.$refs.audioPlayer.pause()
      }
    },
    onLocalMediaProgressUpdate(localMediaProgress) {
      console.log('Got local media progress update', localMediaProgress.progress, JSON.stringify(localMediaProgress))
      this.$store.commit('globals/updateLocalMediaProgress', localMediaProgress)
    },
    onMediaPlayerChanged(data) {
      this.$store.commit('setMediaPlayer', data.value)
    },
    onReady() {
      // The UI is reporting elsewhere we are ready
      this.isReady = true
      this.notifyOnReady()
      if (!this.openedOnLaunch) {
        this.openedOnLaunch = true
        this.openCurrentBook()
      }
    },
    /*
     * "Open my current book when the app starts" (Android; Settings turns it off). In steps:
     *  1. openFromPhone, as the app starts: show the book the player service still holds, else the
     *     last book from the phone if it is downloaded, at the phone's position - no network wait.
     *  2. beforeStartupSync, called by the layout just before the start-up sync (which makes phone
     *     and server agree, newest wins): note the server's position for that book.
     *  3. openCurrentBook, once the app is ready: check the book on screen against the server - switch
     *     book or move with an undo notice, or ask when both sides moved apart - or, with nothing on
     *     screen yet, load the server's current book.
     */
    async openFromPhone() {
      if (this.$platform !== 'android') return
      if ((await this.$localStore.getPreferenceByKey('openPlayerOnLaunch')) === '0') return
      const log = (message) => AbsLogger.info({ tag: 'OpenCurrentBook', message })
      const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms))
      // the player registers its native listeners (and loads its speed) first
      for (let i = 0; i < 30 && !this.$refs.audioPlayer?.listenersReady; i++) await sleep(100)
      // the player service can outlive the screen (left with Back while playing, or closed by Android)
      for (let i = 0; i < 20; i++) {
        const res = await AbsAudioPlayer.resendCurrentSession().catch(() => ({ ready: true }))
        if (res.ready === false) {
          await sleep(100) // service not bound yet
          continue
        }
        if (res.hasSession) {
          log(`the player still had a book (${res.isPlaying ? 'playing' : 'paused'}) - showing it`)
          this.launch = { kept: true }
          this.$refs.audioPlayer?.openFullscreenWhenLoaded()
          return
        }
        break
      }
      const item = await this.getLastPlayerItem()
      if (!item?.libraryItemId?.startsWith('local')) {
        log(item ? 'the last book is streamed - waiting for the server' : 'no last book saved yet - waiting for the server')
        return
      }
      const all = await this.$db.getAllLocalMediaProgress().catch(() => [])
      const prog = (all || []).find((p) => p.localLibraryItemId === item.libraryItemId && (p.localEpisodeId || null) === (item.episodeId || null))
      if (!prog || prog.isFinished) {
        log(prog ? 'the last book is finished - waiting for the server' : 'no saved position on this phone - waiting for the server')
        return
      }
      if (this.currentPlaybackSession) return
      this.launch = { item, phone: { currentTime: prog.currentTime || 0, lastUpdate: prog.lastUpdate || 0 } }
      log(`opening the last book from this phone: ${item.title || item.libraryItemId} at ${this.$secondsToTimestamp(prog.currentTime || 0)}`)
      this.$refs.audioPlayer?.openFullscreenWhenLoaded()
      await this.playLibraryItem({ ...item, paused: true })
    },
    async beforeStartupSync() {
      await Promise.race([this.openFromPhoneDone, new Promise((resolve) => setTimeout(resolve, 3000))]).catch(() => {})
      const item = this.launch?.item
      if (!item?.serverLibraryItemId || !this.$store.state.user.user) return
      const p = this.$store.getters['user/getUserMediaProgress'](item.serverLibraryItemId, item.serverEpisodeId)
      this.launch.server = p ? { currentTime: p.currentTime || 0, lastUpdate: p.lastUpdate || 0, isFinished: !!p.isFinished } : null
      this.launch.serverNoted = true
    },
    async getLastPlayerItem() {
      try {
        return JSON.parse((await this.$localStore.getPreferenceByKey('lastPlayerItem')) || 'null')
      } catch (error) {
        return null
      }
    },
    /** Remember the book in the player, for opening it from the phone on the next start */
    rememberPlayerItem(session) {
      if (!session || this.$platform !== 'android') return
      const local = session.localLibraryItem
      const item = local
        ? { libraryItemId: local.id, episodeId: session.localEpisodeId || null, serverLibraryItemId: session.libraryItemId || null, serverEpisodeId: session.episodeId || null }
        : { libraryItemId: session.libraryItemId, episodeId: session.episodeId || null, serverLibraryItemId: session.libraryItemId, serverEpisodeId: session.episodeId || null }
      if (!item.libraryItemId) return
      this.$localStore.setPreferenceByKey('lastPlayerItem', JSON.stringify({ ...item, title: session.displayTitle || '' }))
    },
    /** Step 3 (also when coming back after 5+ minutes away) */
    async openCurrentBook() {
      if (this.$platform !== 'android') return
      const log = (message) => AbsLogger.info({ tag: 'OpenCurrentBook', message })
      if ((await this.$localStore.getPreferenceByKey('openPlayerOnLaunch')) === '0') {
        log('turned off in settings')
        return
      }
      const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms))
      await Promise.race([this.openFromPhoneDone, sleep(5000)]).catch(() => {})
      const launch = this.launch
      if (launch && !launch.checked) {
        launch.checked = true
        if (launch.item) {
          try {
            await this.checkPhoneBookWithServer(launch, log)
          } catch (error) {
            log(`server check failed: ${error?.message || error}`)
          }
          return
        }
      }
      if (this.currentPlaybackSession) {
        log('a book is already loaded - opening it full screen')
        this.$refs.audioPlayer?.expandToFullscreen()
        return
      }
      // the server sign-in can finish after the app reports ready: give it up to 10 s
      for (let i = 0; i < 20 && !this.$store.state.user.user && this.$store.state.networkConnected; i++) await sleep(500)
      const item = await this.findCurrentBook(log)
      if (!item) {
        log('no book in progress found')
        return
      }
      if (this.currentPlaybackSession) {
        log('a book was loaded meanwhile - opening it full screen')
        this.$refs.audioPlayer?.expandToFullscreen()
        return
      }
      log(`loading ${item.libraryItemId} paused, full screen`)
      this.$refs.audioPlayer?.openFullscreenWhenLoaded()
      this.playLibraryItem({ ...item, paused: true })
    },
    /**
     * The book on screen came from the phone. Newest wins, as in the rest of the app:
     *  - another book was listened to more recently elsewhere: switch to it (undo notice)
     *  - same book, server newer and further along: move there (undo notice)
     *  - the newer side is BEHIND the older one (listened offline here and elsewhere, or rewound): ask
     */
    async checkPhoneBookWithServer(launch, log) {
      const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms))
      for (let i = 0; i < 20 && !this.$store.state.user.user && this.$store.state.networkConnected; i++) await sleep(500)
      if (!this.$store.state.user.user || !this.$store.state.networkConnected) {
        log("offline - keeping this phone's position")
        return
      }
      const { item, phone } = launch
      const server = launch.serverNoted ? launch.server : null
      const data = await this.$nativeHttp.get('/api/me/items-in-progress?limit=10', { connectTimeout: 7000, readTimeout: 7000 })
      const latest = (data?.libraryItems || []).find(this.hasAudioInProgress)
      const sameBook = latest && latest.id === item.serverLibraryItemId && (latest.recentEpisode?.id || null) === (item.serverEpisodeId || null)
      const lastHere = Math.max(phone?.lastUpdate || 0, server?.lastUpdate || 0)
      const finishedElsewhere = !!server?.isFinished && server.lastUpdate > (phone?.lastUpdate || 0)
      if (finishedElsewhere) log('this book was finished on another device')
      if (latest && !sameBook && ((latest.progressLastUpdate || 0) > lastHere || finishedElsewhere)) {
        const title = latest.recentEpisode?.title || latest.media?.metadata?.title || ''
        log(`"${title}" was listened to more recently on another device - switching to it`)
        const next = await this.toPlayable(latest, log)
        this.$refs.audioPlayer?.openFullscreenWhenLoaded()
        await this.playLibraryItem({ ...next, paused: true })
        this.undoToast(this.$getString('ToastSwitchedBook', [title]), () => {
          log('undo: back to the previous book')
          this.$refs.audioPlayer?.openFullscreenWhenLoaded()
          this.playLibraryItem({ ...item, paused: true })
        })
        return
      }
      if (!phone || !server || finishedElsewhere) {
        if (!finishedElsewhere) log(`nothing to compare (phone: ${!!phone}, server: ${!!server})`)
        return
      }
      const L = phone.currentTime
      const S = server.currentTime
      if (Math.abs(S - L) <= 30) {
        log('phone and server agree')
        return
      }
      const serverNewer = server.lastUpdate > phone.lastUpdate
      const newerPos = serverNewer ? S : L
      const olderPos = serverNewer ? L : S
      if (newerPos < olderPos - 30) {
        log(`positions disagree: phone ${this.$secondsToTimestamp(L)}, server ${this.$secondsToTimestamp(S)} - asking`)
        const when = (ms) => new Date(ms).toLocaleString([], { month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit' })
        const { value } = await Dialog.confirm({
          title: this.$strings.HeaderWhichPosition,
          message: this.$getString('MessageWhichPosition', [this.$secondsToTimestamp(L), when(phone.lastUpdate), this.$secondsToTimestamp(S), when(server.lastUpdate)]),
          okButtonTitle: this.$strings.ButtonPositionServer,
          cancelButtonTitle: this.$strings.ButtonPositionThisPhone
        })
        log(`chosen: ${value ? 'server' : 'this phone'}`)
        await this.moveTo(value ? S : L, log)
      } else if (serverNewer) {
        log(`server is newer and further along (${this.$secondsToTimestamp(S)}) - moving there`)
        await this.moveTo(S, log)
        this.undoToast(this.$getString('ToastMovedToPosition', [this.$secondsToTimestamp(S)]), () => {
          log(`undo: back to ${this.$secondsToTimestamp(L)}`)
          this.moveTo(L, log)
        })
      } else {
        log(`this phone is newer and further along (${this.$secondsToTimestamp(L)}) - keeping it`)
        await this.moveTo(L, log)
      }
    },
    hasAudioInProgress(i) {
      // (ebooks in progress are listed too - skip anything without audio)
      return i.mediaType === 'podcast' ? !!i.recentEpisode : (i.media?.numTracks || i.media?.duration) > 0
    },
    /** Play the downloaded copy of a server item when there is one, as the book card's play button does */
    async toPlayable(li, log = () => {}) {
      const episodeId = li.recentEpisode?.id || null
      const local = await this.$db.getLocalLibraryItemByLId(li.id).catch(() => null)
      const localEpisode = local && episodeId ? (local.media?.episodes || []).find((ep) => ep.serverEpisodeId === episodeId) : null
      if (local && (!episodeId || localEpisode)) {
        log('using the downloaded copy')
        return { libraryItemId: local.id, episodeId: localEpisode?.id || null, serverLibraryItemId: li.id, serverEpisodeId: episodeId }
      }
      return { libraryItemId: li.id, episodeId }
    },
    /** Move the paused player to a position and save it on the server and the phone, so the next start agrees */
    async moveTo(time, log = () => {}) {
      const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms))
      for (let i = 0; i < 50 && (!this.$refs.audioPlayer || this.$refs.audioPlayer.showLoadingState || this.$refs.audioPlayer.seekLoading); i++) await sleep(200)
      if (this.$refs.audioPlayer?.isPlaying) {
        log('already playing - not moving')
        return
      }
      if (Math.abs((this.$refs.audioPlayer?.currentTime || 0) - time) > 1) this.$refs.audioPlayer?.seek(time)
      const session = this.currentPlaybackSession
      if (!session?.libraryItemId || !this.$store.state.user.user) return
      const path = `/api/me/progress/${session.libraryItemId}${session.episodeId ? `/${session.episodeId}` : ''}`
      try {
        const current = await this.$nativeHttp.get(path).catch(() => null)
        if (!current || Math.abs((current.currentTime || 0) - time) > 1) {
          const duration = session.duration || current?.duration || 0
          await this.$nativeHttp.patch(path, { currentTime: time, ...(duration ? { progress: Math.min(1, time / duration) } : {}) })
        }
        const saved = await this.$nativeHttp.get(path)
        const local = this.getLocalMediaProgressForCurrentSession()
        if (local && saved) await this.syncServerMediaProgressWithLocalMediaProgress(local.id, saved)
      } catch (error) {
        log(`saving the position failed: ${error?.message || error}`)
      }
    },
    undoToast(message, undo) {
      let undone = false
      this.$toast.info(message, {
        timeout: 10000,
        closeOnClick: true,
        onClick: () => {
          if (undone) return
          undone = true
          undo()
        }
      })
    },
    /** The most recently listened, unfinished audiobook or episode: from the server, else from this phone's downloads */
    async findCurrentBook(log = () => {}) {
      if (this.$store.state.user.user && this.$store.state.networkConnected) {
        let li = null
        try {
          const data = await this.$nativeHttp.get('/api/me/items-in-progress?limit=10', { connectTimeout: 7000, readTimeout: 7000 })
          li = (data?.libraryItems || []).find(this.hasAudioInProgress)
          log(`server: ${(data?.libraryItems || []).length} in progress, current: ${li ? li.media?.metadata?.title || li.id : 'none'}`)
          if (!li) return null
        } catch (error) {
          log(`server request failed (${error?.message || error}) - trying this phone's downloads`)
        }
        if (li) return this.toPlayable(li, log)
      } else {
        log(`not signed in to the server (user: ${!!this.$store.state.user.user}, network: ${!!this.$store.state.networkConnected}) - trying this phone's downloads`)
      }
      const progress = (this.$store.state.globals.localMediaProgress || [])
        .filter((p) => p.localLibraryItemId && !p.isFinished && p.currentTime > 0)
        .sort((a, b) => (b.lastUpdate || 0) - (a.lastUpdate || 0))[0]
      if (!progress) return null
      log(`downloads: newest progress is ${progress.localLibraryItemId}`)
      return { libraryItemId: progress.localLibraryItemId, episodeId: progress.localEpisodeId || null, serverLibraryItemId: progress.libraryItemId || null, serverEpisodeId: progress.episodeId || null }
    },
    notifyOnReady() {
      // TODO: was used on iOS to open last played media. May be removed
      if (!this.isIos) return

      // If settings aren't loaded yet, native player will receive incorrect settings
      console.log('Notify on ready... settingsLoaded:', this.settingsLoaded, 'isReady:', this.isReady)
      if (this.settingsLoaded && this.isReady && this.$store.state.isFirstAudioLoad) {
        this.$store.commit('setIsFirstAudioLoad', false) // Only run this once on app launch
        AbsAudioPlayer.onReady()
      }
    },
    playbackTimeUpdate(currentTime) {
      this.$refs.audioPlayer?.seek(currentTime)
    },
    /**
     * Fetch the current user's media progress from the server for a given library item / episode.
     * Returns the server media progress object, or null if the request fails, times out, or the
     * response doesn't match the requested library item.
     *
     * The audio player's loading state is shown while the request is in flight so the user
     * doesn't tap play before we have a chance to update the timestamps. The request timeout
     * is 7 seconds so a slow/unresponsive server doesn't block the user for long.
     */
    async getServerMediaProgressForCurrentSession() {
      if (!this.$store.state.user.user || !this.$store.state.networkConnected) return null
      const libraryItemId = this.currentPlaybackSession?.libraryItemId
      const episodeId = this.currentPlaybackSession?.episodeId
      if (!libraryItemId) return null

      if (this.$refs.audioPlayer?.isCheckingServerProgress) {
        console.log('[AudioPlayerContainer] getServerMediaProgressForCurrentSession: already checking server progress')
        return null
      }

      const url = episodeId ? `/api/me/progress/${libraryItemId}/${episodeId}` : `/api/me/progress/${libraryItemId}`

      this.$refs.audioPlayer?.setIsCheckingServerProgress(true)
      try {
        const data = await this.$nativeHttp.get(url, { connectTimeout: 7000, readTimeout: 7000 })
        if (!data || data.libraryItemId !== libraryItemId) return null
        return data
      } catch (error) {
        console.error('[AudioPlayerContainer] Failed to get server media progress', error)
        return null
      } finally {
        this.$refs.audioPlayer?.setIsCheckingServerProgress(false)
      }
    },
    getLocalMediaProgressForCurrentSession() {
      if (!this.currentPlaybackSession) return null
      return this.$store.getters['globals/getLocalMediaProgressById'](this.currentPlaybackSession.localLibraryItem?.id, this.currentPlaybackSession.localEpisodeId)
    },
    /**
     * Sync the server media progress with the local media progress
     */
    async syncServerMediaProgressWithLocalMediaProgress(localMediaProgressId, serverMediaProgress) {
      try {
        const newLocalMediaProgress = await this.$db.syncServerMediaProgressWithLocalMediaProgress({
          localMediaProgressId,
          mediaProgress: serverMediaProgress
        })
        if (newLocalMediaProgress?.id) {
          this.$store.commit('globals/updateLocalMediaProgress', newLocalMediaProgress)
        }
      } catch (error) {
        console.error('[AudioPlayerContainer] Failed to sync server progress with local media progress', error)
      }
    },
    /**
     * Check if the server media progress is more recent than the local media progress and sync if so
     */
    async checkSyncServerProgressWithLocalProgress(localMediaProgress) {
      if (!localMediaProgress) return
      console.log('[AudioPlayerContainer] checkSyncServerProgressWithLocalProgress: checking server media progress for local media item open in player')
      const serverMediaProgress = await this.getServerMediaProgressForCurrentSession()
      if (!serverMediaProgress?.lastUpdate || serverMediaProgress.lastUpdate <= localMediaProgress.lastUpdate) return

      console.log('[AudioPlayerContainer] checkSyncServerProgressWithLocalProgress: server progress is more recent than local progress. Server current time:', serverMediaProgress.currentTime, 'vs local', localMediaProgress.currentTime, `(server lastUpdate=${serverMediaProgress.lastUpdate} > local lastUpdate=${localMediaProgress.lastUpdate})`)
      if (!this.$refs.audioPlayer?.isPlaying && serverMediaProgress.currentTime !== localMediaProgress.currentTime) {
        // Use seek() so the native audio player's current session is updated
        this.$refs.audioPlayer.seek(serverMediaProgress.currentTime)
      }

      await this.syncServerMediaProgressWithLocalMediaProgress(localMediaProgress.id, serverMediaProgress)
    },
    /**
     * When socket is reconnected after a delay, if a local media item is open in the player (paused)
     * we fetch the server media progress and sync it if it is more recent than the local progress
     *
     * If there is no socket connection we may have missed external progress updates
     */
    async socketReconnected() {
      if (!this.currentPlaybackSession) return
      // dont update timestamps if player is playing
      if (this.$refs.audioPlayer?.isPlaying) return

      if (this.$refs.audioPlayer.isLocalPlayMethod) {
        const localMediaProgress = this.getLocalMediaProgressForCurrentSession()
        if (!localMediaProgress) {
          console.error('[AudioPlayerContainer] socket reconnected: Local media progress not found')
          return
        }

        await this.checkSyncServerProgressWithLocalProgress(localMediaProgress)
      }
    },
    /**
     * When device re-gains focus then refresh the timestamps in the audio player
     * if local item is open then fetch the server media progress and update if more recent
     */
    async deviceFocused(hasFocus) {
      // back after 5+ minutes away: open the current book full screen, as on app start
      if (!hasFocus) this.lostFocusAt = Date.now()
      else if (this.lostFocusAt && Date.now() - this.lostFocusAt >= 5 * 60 * 1000 && !this.$refs.audioPlayer?.showFullscreen) {
        this.lostFocusAt = 0
        this.openCurrentBook()
      }
      if (!this.currentPlaybackSession || !hasFocus) return
      // dont update timestamps if player is playing
      if (this.$refs.audioPlayer?.isPlaying) return

      if (this.$refs.audioPlayer.isLocalPlayMethod) {
        const localMediaProgress = this.getLocalMediaProgressForCurrentSession()
        if (!localMediaProgress) {
          console.error('[AudioPlayerContainer] device visibility: Local media progress not found')
          return
        }

        console.log('[AudioPlayerContainer] device visibility: found local media progress', localMediaProgress.currentTime, 'last time in player is', this.currentTime)
        this.$refs.audioPlayer.currentTime = localMediaProgress.currentTime
        this.$refs.audioPlayer.timeupdate()

        await this.checkSyncServerProgressWithLocalProgress(localMediaProgress)
      } else {
        // server item so fetch server media progress and update player time
        console.log('[AudioPlayerContainer] device visibility: checking server media progress for server media item open in player')
        const data = await this.getServerMediaProgressForCurrentSession()
        if (!data) return
        if (!this.$refs.audioPlayer?.isPlaying) {
          console.log('[AudioPlayerContainer] device visibility: got server media progress', data.currentTime, 'last time in player is', this.currentTime)
          // Only seek if the difference is greater than 1 second
          if (Math.abs(data.currentTime - this.currentTime) > 1) {
            // Use seek() so the native audio player's current session is updated
            this.$refs.audioPlayer.seek(data.currentTime)
          }
        }
      }
    }
  },
  async mounted() {
    // before the awaits below: the layout can report ready while they are still running, and the
    // "open my current book" step would never run
    this.$eventBus.$on('abs-ui-ready', this.onReady)
    // open the last book from the phone right away (Android, setting on)
    this.openFromPhoneDone = this.openFromPhone().catch((error) => AbsLogger.error({ tag: 'OpenCurrentBook', message: `opening from the phone failed: ${error?.message || error}` }))
    this.onLocalMediaProgressUpdateListener = await AbsAudioPlayer.addListener('onLocalMediaProgressUpdate', this.onLocalMediaProgressUpdate)
    this.onSleepTimerEndedListener = await AbsAudioPlayer.addListener('onSleepTimerEnded', this.onSleepTimerEnded)
    this.onSleepTimerSetListener = await AbsAudioPlayer.addListener('onSleepTimerSet', this.onSleepTimerSet)
    this.onMediaPlayerChangedListener = await AbsAudioPlayer.addListener('onMediaPlayerChanged', this.onMediaPlayerChanged)

    this.playbackSpeed = this.$store.getters['user/getUserSetting']('playbackRate')
    console.log(`[AudioPlayerContainer] Init Playback Speed: ${this.playbackSpeed}`)

    this.$eventBus.$on('play-item', this.playLibraryItem)
    this.$eventBus.$on('pause-item', this.pauseItem)
    this.$eventBus.$on('close-stream', this.closeStreamOnly)
    this.$eventBus.$on('cast-local-item', this.castLocalItem)
    this.$eventBus.$on('user-settings', this.settingsUpdated)
    this.$eventBus.$on('playback-time-update', this.playbackTimeUpdate)
    this.$eventBus.$on('device-focus-update', this.deviceFocused)
    this.$eventBus.$on('socket-reconnected', this.socketReconnected)
  },
  beforeDestroy() {
    this.onLocalMediaProgressUpdateListener?.remove()
    this.onSleepTimerEndedListener?.remove()
    this.onSleepTimerSetListener?.remove()
    this.onMediaPlayerChangedListener?.remove()

    this.$eventBus.$off('abs-ui-ready', this.onReady)
    this.$eventBus.$off('play-item', this.playLibraryItem)
    this.$eventBus.$off('pause-item', this.pauseItem)
    this.$eventBus.$off('close-stream', this.closeStreamOnly)
    this.$eventBus.$off('cast-local-item', this.castLocalItem)
    this.$eventBus.$off('user-settings', this.settingsUpdated)
    this.$eventBus.$off('playback-time-update', this.playbackTimeUpdate)
    this.$eventBus.$off('device-focus-update', this.deviceFocused)
    this.$eventBus.$off('socket-reconnected', this.socketReconnected)
  }
}
</script>
