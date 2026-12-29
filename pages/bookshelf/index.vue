<template>
  <div class="w-full h-full min-h-full relative">
    <!-- MediaServer fork: with shelves on screen, the status floats over them so they don't jump when it goes away -->
    <div v-if="shelves.length && (attemptingConnection || isLoading)" class="absolute top-0 left-0 w-full pt-2 flex justify-center z-40 pointer-events-none">
      <div class="flex items-center rounded-full bg-bg bg-opacity-90 shadow-lg px-4 py-1">
        <widgets-loading-spinner />
        <p class="pl-3 text-sm">{{ attemptingConnection ? $strings.MessageAttemptingServerConnection : $strings.MessageLoadingServerData }}</p>
      </div>
    </div>
    <div v-else-if="attemptingConnection" class="w-full pt-4 flex items-center justify-center">
      <widgets-loading-spinner />
      <p class="pl-4">{{ $strings.MessageAttemptingServerConnection }}</p>
    </div>

    <div class="w-full" :class="{ 'py-6': altViewEnabled }">
      <template v-for="(shelf, index) in shelves">
        <bookshelf-shelf :key="shelf.id" :label="getShelfLabel(shelf)" :entities="shelf.entities" :type="shelf.type" :style="{ zIndex: shelves.length - index }" />
      </template>
    </div>

    <div v-if="!shelves.length && !isLoading" class="absolute top-0 left-0 w-full h-full flex items-center justify-center">
      <div>
        <p class="mb-4 text-center text-xl">
          {{ $strings.MessageBookshelfEmpty }}
        </p>
        <div class="w-full" v-if="!user">
          <div class="flex justify-center items-center mb-3">
            <span class="material-symbols text-error text-lg">cloud_off</span>
            <p class="pl-2 text-error text-sm">{{ $strings.MessageAudiobookshelfServerNotConnected }}</p>
          </div>
        </div>
        <div class="flex justify-center">
          <ui-btn v-if="!user" small @click="$router.push('/connect')" class="w-32">{{ $strings.ButtonConnect }}</ui-btn>
        </div>
      </div>
    </div>
    <div v-else-if="!shelves.length && isLoading && !attemptingConnection" class="absolute top-0 left-0 z-50 w-full h-full flex items-center justify-center">
      <ui-loading-indicator :text="$strings.MessageLoading" />
    </div>
  </div>
</template>

<script>
import { AbsLogger } from '@/plugins/capacitor'

// MediaServer fork: the last home screen from the server, shown straight away on the next app start
const SAVED_SHELVES_KEY = 'savedHomeShelves'

export default {
  props: {},
  data() {
    return {
      shelves: [],
      isFirstNetworkConnection: true,
      lastServerFetch: 0,
      lastServerFetchLibraryId: null,
      lastLocalFetch: 0,
      localLibraryItems: [],
      isLoading: false,
      showingSavedShelves: false,
      usedSavedLibraries: false,
      loggedServerShelves: false
    }
  },
  watch: {
    networkConnected(newVal) {
      // Update shelves when network connect status changes
      console.log(`[categories] Network changed to ${newVal} - fetch categories. ${this.lastServerFetch}/${this.lastLocalFetch}`)

      if (newVal) {
        // Fetch right away the first time network connects
        if (this.isFirstNetworkConnection) {
          this.isFirstNetworkConnection = false
          console.log(`[categories] networkConnected true first network connection. lastServerFetch=${this.lastServerFetch}`)
          this.fetchCategories()
          return
        }

        setTimeout(() => {
          // Using timeout because making this fetch as soon as network gets connected will often fail on Android
          console.log(`[categories] networkConnected true so fetching categories. lastServerFetch=${this.lastServerFetch}`)
          this.fetchCategories()
        }, 4000)
      } else {
        console.log(`[categories] networkConnected false so fetching categories`)
        this.fetchCategories()
      }
    },
    user(newVal, oldVal) {
      if ((newVal && !oldVal) || (!newVal && oldVal)) {
        console.log(`[categories] user changed so fetching categories`)
        this.fetchCategories()
      }
    },
    appStartupDone(done) {
      // MediaServer fork: couldn't sign in on start-up - swap the saved home screen for this phone's downloads
      if (done && this.showingSavedShelves && !this.user) {
        if (this.usedSavedLibraries) this.$store.commit('libraries/reset') // back to the signed-out state
        this.usedSavedLibraries = false
        this.lastLocalFetch = 0
        this.fetchCategories()
      }
    }
  },
  computed: {
    user() {
      return this.$store.state.user.user
    },
    networkConnected() {
      return this.$store.state.networkConnected
    },
    isIos() {
      return this.$platform === 'ios'
    },
    currentLibraryName() {
      return this.$store.getters['libraries/getCurrentLibraryName']
    },
    currentLibraryId() {
      return this.$store.state.libraries.currentLibraryId
    },
    currentLibraryMediaType() {
      return this.$store.getters['libraries/getCurrentLibraryMediaType']
    },
    currentLibraryIsPodcast() {
      return this.currentLibraryMediaType === 'podcast'
    },
    altViewEnabled() {
      return this.$store.getters['getAltViewEnabled']
    },
    localMediaProgress() {
      return this.$store.state.globals.localMediaProgress
    },
    attemptingConnection() {
      return this.$store.state.attemptingConnection
    },
    appStartupDone() {
      return this.$store.state.appStartupDone
    }
  },
  methods: {
    getShelfLabel(shelf) {
      if (shelf.labelStringKey && this.$strings[shelf.labelStringKey]) return this.$strings[shelf.labelStringKey]
      return shelf.label
    },
    getLocalMediaItemCategories() {
      const localMedia = this.localLibraryItems
      if (!localMedia?.length) return []

      const categories = []
      const books = []
      const podcasts = []
      const booksContinueListening = []
      const podcastEpisodesContinueListening = []
      localMedia.forEach((item) => {
        if (item.mediaType == 'book') {
          item.progress = this.$store.getters['globals/getLocalMediaProgressById'](item.id)
          if (item.progress && !item.progress.isFinished && item.progress.progress > 0) booksContinueListening.push(item)
          books.push(item)
        } else if (item.mediaType == 'podcast') {
          const podcastEpisodeItemCloner = { ...item }
          item.media.episodes = item.media.episodes.map((ep) => {
            ep.progress = this.$store.getters['globals/getLocalMediaProgressById'](item.id, ep.id)
            if (ep.progress && !ep.progress.isFinished && ep.progress.progress > 0) {
              podcastEpisodesContinueListening.push({
                ...podcastEpisodeItemCloner,
                recentEpisode: ep
              })
            }
            return ep
          })
          podcasts.push(item)
        }
      })

      // Local continue listening shelves, only shown offline
      if (booksContinueListening.length) {
        categories.push({
          id: 'local-books-continue',
          label: this.$strings.LabelContinueBooks,
          type: 'book',
          localOnly: true,
          entities: booksContinueListening.sort((a, b) => {
            if (a.progress && b.progress) {
              return b.progress.lastUpdate > a.progress.lastUpdate ? 1 : -1
            }
            return 0
          })
        })
      }
      if (podcastEpisodesContinueListening.length) {
        categories.push({
          id: 'local-episodes-continue',
          label: this.$strings.LabelContinueEpisodes,
          type: 'episode',
          localOnly: true,
          entities: podcastEpisodesContinueListening.sort((a, b) => {
            if (a.recentEpisode.progress && b.recentEpisode.progress) {
              return b.recentEpisode.progress.lastUpdate > a.recentEpisode.progress.lastUpdate ? 1 : -1
            }
            return 0
          })
        })
      }

      // Local books and local podcast shelves
      if (books.length) {
        categories.push({
          id: 'local-books',
          label: this.$strings.LabelLocalBooks,
          type: 'book',
          entities: books.sort((a, b) => {
            if (a.progress && a.progress.isFinished) return 1
            else if (b.progress && b.progress.isFinished) return -1
            else if (a.progress && b.progress) {
              return b.progress.lastUpdate > a.progress.lastUpdate ? 1 : -1
            }
            return 0
          })
        })
      }
      if (podcasts.length) {
        categories.push({
          id: 'local-podcasts',
          label: this.$strings.LabelLocalPodcasts,
          type: 'podcast',
          entities: podcasts
        })
      }

      return categories
    },
    async fetchCategories() {
      console.log(`[categories] fetchCategories networkConnected=${this.networkConnected}, lastServerFetch=${this.lastServerFetch}, lastLocalFetch=${this.lastLocalFetch}`)

      // TODO: Find a better way to keep the shelf up-to-date with local vs server library because this is a disaster
      const isConnectedToServerWithInternet = this.user && this.currentLibraryId && this.networkConnected
      if (!isConnectedToServerWithInternet && this.showingSavedShelves && !this.$store.state.appStartupDone) {
        // MediaServer fork: still signing in - keep the saved home screen up until that's settled
        console.log('[categories] fetchCategories: still signing in, keeping the saved home screen')
        return
      }
      if (isConnectedToServerWithInternet) {
        if (this.lastServerFetch && Date.now() - this.lastServerFetch < 5000 && this.lastServerFetchLibraryId == this.currentLibraryId) {
          console.log(`[categories] fetchCategories server fetch was ${Date.now() - this.lastServerFetch}ms ago so not doing it.`)
          return
        } else {
          console.log(`[categories] fetchCategories fetching from server. Last was ${this.lastServerFetch ? Date.now() - this.lastServerFetch + 'ms' : 'Never'} ago. lastServerFetchLibraryId=${this.lastServerFetchLibraryId} and currentLibraryId=${this.currentLibraryId}`)
          this.lastServerFetchLibraryId = this.currentLibraryId
          this.lastServerFetch = Date.now()
          this.lastLocalFetch = 0
        }
      } else {
        if (this.lastLocalFetch && Date.now() - this.lastLocalFetch < 5000) {
          console.log(`[categories] fetchCategories local fetch was ${Date.now() - this.lastLocalFetch}ms ago so not doing it.`)
          return
        } else {
          console.log(`[categories] fetchCategories fetching from local. Last was ${this.lastLocalFetch ? Date.now() - this.lastLocalFetch + 'ms' : 'Never'} ago`)
          this.lastServerFetchLibraryId = null
          this.lastServerFetch = 0
          this.lastLocalFetch = Date.now()
        }
      }

      this.isLoading = true

      // MediaServer fork: ask the server while this phone's downloads are read, not after
      const serverRequest = isConnectedToServerWithInternet
        ? this.$nativeHttp.get(`/api/libraries/${this.currentLibraryId}/personalized?minified=1&include=rssfeed,numEpisodesIncomplete`, { connectTimeout: 10000 }).catch((error) => {
            console.error('[categories] Failed to fetch categories', error)
            return []
          })
        : null

      // Set local library items first
      this.localLibraryItems = await this.$db.getLocalLibraryItems()
      const localCategories = this.getLocalMediaItemCategories()
      if (!serverRequest || !this.showingSavedShelves) {
        // (the saved home screen, if shown, stays up until the server answers)
        this.shelves = localCategories
        this.showingSavedShelves = false
        console.log('[categories] Local shelves set', this.shelves.length, this.lastLocalFetch)
      }

      if (serverRequest) {
        const categories = await serverRequest
        if (!categories.length) {
          // Failed to load categories so use local shelves
          console.warn(`[categories] Failed to get server categories so using local categories`)
          this.lastServerFetch = 0
          this.lastLocalFetch = Date.now()
          this.shelves = localCategories
          this.showingSavedShelves = false
          this.isLoading = false
          console.log('[categories] Local shelves set from failure', this.shelves.length, this.lastLocalFetch)
          return
        }

        const shelvesJson = JSON.stringify(categories) // saved before this phone's downloads are attached
        // Only add the local shelf with the same media type (the library list may still be loading - then go by the shelves)
        this.shelves = this.withLocalShelves(categories, this.currentLibraryMediaType || this.guessMediaType(categories))
        this.showingSavedShelves = false
        this.saveShelves(shelvesJson)
        console.log('[categories] Server shelves set', this.shelves.length, this.lastServerFetch)
        if (!this.loggedServerShelves) {
          this.loggedServerShelves = true
          AbsLogger.info({ tag: 'Startup', message: `home screen: server shelves shown at ${Math.round(window.performance?.now?.() || 0)} ms` })
        }
      }

      this.isLoading = false
    },
    // server shelves with this phone's copies attached, plus the downloads shelf of the same media type
    withLocalShelves(categories, mediaType) {
      const shelves = categories.map((cat) => {
        if (cat.type == 'book' || cat.type == 'podcast' || cat.type == 'episode') {
          // Map localLibraryItem to entities
          cat.entities = cat.entities.map((entity) => {
            const localLibraryItem = this.localLibraryItems.find((lli) => {
              return lli.libraryItemId == entity.id
            })
            if (localLibraryItem) {
              entity.localLibraryItem = localLibraryItem
            }
            return entity
          })
        }
        return cat
      })
      const localShelves = this.getLocalMediaItemCategories().filter((cat) => cat.type === mediaType && !cat.localOnly)
      return shelves.concat(localShelves)
    },
    guessMediaType(categories) {
      return categories.some((cat) => cat.type === 'podcast' || cat.type === 'episode') ? 'podcast' : 'book'
    },
    /**
     * MediaServer fork: show the home screen saved on the last visit straight away, while the app signs in.
     * Only for the same server login and library; replaced as soon as the server answers.
     */
    async showSavedShelves() {
      if (this.user || this.$store.state.appStartupDone) return false
      try {
        const raw = await this.$localStore.getPreferenceByKey(SAVED_SHELVES_KEY)
        const saved = raw ? JSON.parse(raw) : null
        if (!saved?.shelves?.length) return false
        const deviceData = await this.$db.getDeviceData()
        if (!deviceData?.lastServerConnectionConfigId || saved.serverConfigId !== deviceData.lastServerConnectionConfigId) return false
        const lastLibraryId = await this.$localStore.getLastLibraryId()
        if (lastLibraryId && saved.libraryId !== lastLibraryId) return false

        this.localLibraryItems = await this.$db.getLocalLibraryItems()
        // the real thing may have got here first
        if (this.user || this.$store.state.appStartupDone || this.loggedServerShelves) return false

        this.$store.commit('user/setCachedServerAddress', saved.serverAddress)
        if (saved.libraries?.length && !this.$store.state.libraries.libraries.length) {
          // the library settings decide the cover shape - without them the covers would change shape once signed in
          this.$store.commit('libraries/set', saved.libraries)
          this.$store.commit('libraries/setCurrentLibrary', saved.libraryId)
          this.usedSavedLibraries = true
        }
        this.shelves = this.withLocalShelves(saved.shelves, saved.mediaType || this.guessMediaType(saved.shelves))
        this.showingSavedShelves = true
        this.isLoading = true
        AbsLogger.info({ tag: 'Startup', message: `home screen: saved copy shown at ${Math.round(window.performance?.now?.() || 0)} ms` })
        return true
      } catch (error) {
        console.error('[categories] showSavedShelves failed', error)
        return false
      }
    },
    async saveShelves(shelvesJson) {
      // the library list loads alongside the shelves - wait for it (it's saved too)
      for (let i = 0; i < 50 && !this.$store.state.libraries.lastLoad; i++) {
        await new Promise((resolve) => setTimeout(resolve, 200))
      }
      if (!this.$store.state.libraries.lastLoad) return
      const meta = {
        serverConfigId: this.$store.getters['user/getServerConnectionConfigId'],
        serverAddress: this.$store.getters['user/getServerAddress'],
        libraryId: this.currentLibraryId,
        mediaType: this.currentLibraryMediaType,
        libraries: this.$store.state.libraries.libraries
      }
      if (!meta.serverConfigId || !meta.serverAddress || !meta.libraryId || !meta.libraries?.length) return
      const json = JSON.stringify(meta)
      this.$localStore.setPreferenceByKey(SAVED_SHELVES_KEY, `${json.slice(0, -1)},"savedAt":${Date.now()},"shelves":${shelvesJson}}`)
    },
    libraryChanged() {
      if (this.currentLibraryId) {
        console.log(`[categories] libraryChanged so fetching categories`)
        this.fetchCategories()
      }
    },
    audiobookAdded(audiobook) {
      // TODO: Check if audiobook would be on this shelf
      if (!this.search) {
        this.fetchCategories()
      }
    },
    audiobookUpdated(audiobook) {
      this.shelves.forEach((shelf) => {
        if (shelf.type === 'books') {
          shelf.entities = shelf.entities.map((ent) => {
            if (ent.id === audiobook.id) {
              return audiobook
            }
            return ent
          })
        } else if (shelf.type === 'series') {
          shelf.entities.forEach((ent) => {
            ent.books = ent.books.map((book) => {
              if (book.id === audiobook.id) return audiobook
              return book
            })
          })
        }
      })
    },
    removeBookFromShelf(audiobook) {
      this.shelves.forEach((shelf) => {
        if (shelf.type === 'books') {
          shelf.entities = shelf.entities.filter((ent) => {
            return ent.id !== audiobook.id
          })
        } else if (shelf.type === 'series') {
          shelf.entities.forEach((ent) => {
            ent.books = ent.books.filter((book) => {
              return book.id !== audiobook.id
            })
          })
        }
      })
    },
    initListeners() {
      this.$eventBus.$on('library-changed', this.libraryChanged)
    },
    removeListeners() {
      this.$eventBus.$off('library-changed', this.libraryChanged)
    }
  },
  async mounted() {
    if (this.$route.query.error) {
      this.$toast.error(this.$route.query.error)
    }

    this.initListeners()
    await this.$store.dispatch('globals/loadLocalMediaProgress')
    await this.showSavedShelves()
    console.log(`[categories] mounted so fetching categories`)
    this.fetchCategories()
  },
  beforeDestroy() {
    this.removeListeners()
  }
}
</script>
