# State Management

Chamilo uses **Pinia** for the state that several components share, such as the current user or the current course. The state of a single page stays in its component or composable.

## Pinia Stores

The Pinia stores live directly in `assets/vue/store/`:

| Store file | Composable | Purpose |
|-----------|-----------|---------|
| `securityStore.js` | `useSecurityStore` | Authenticated user, login/logout, session check |
| `cidReq.js` | `useCidReqStore` | Current course/session context (course ID, session ID) |
| `courseSettingStore.js` | `useCourseSettings` | Course-level settings cache |
| `enrolledStore.js` | `useEnrolledStore` | User enrollment data |
| `platformConfig.js` | `usePlatformConfig` | Platform configuration, plugins, theme, OAuth2 providers |
| `messageRelUserStore.js` | `useMessageRelUserStore` | Messaging state |
| `socialStore.js` | `useSocialStore` | Social network state |
| `resourceNodeStore.js` | `useResourceNodeStore` | Resource node of the current page, shared by the breadcrumb and the document list (from v3.1) |

### Security Store

```javascript
const securityStore = useSecurityStore()

// Check if user is logged in
if (securityStore.isAuthenticated) { ... }

// Access current user object
const user = securityStore.user
```

### CID Request Store

Tracks the current course/session context — required for any course-scoped API operation:

```javascript
const cidReqStore = useCidReqStore()

// Current course and session objects
const course = cidReqStore.course
const session = cidReqStore.session
```

### Course Settings Store

Caches course-level settings to avoid repeated API calls:

```javascript
const courseSettings = useCourseSettings()
const value = courseSettings.getSetting('exercise_generator')
```

### Platform Config Store

Holds platform-wide configuration fetched from `/platform-config/list`:

```javascript
const platformConfig = usePlatformConfig()

// Loaded settings array, active theme, enabled plugins, OAuth2 providers
const theme = platformConfig.visualTheme
const plugins = platformConfig.plugins
```

## Entity Data

A list or a form does not need a store. Call a service of `assets/vue/services/` and keep the answer in the component or in a composable:

```javascript
import { ref } from "vue"
import pageService from "../services/pageService"

const pages = ref([])

async function loadPages() {
  const { items } = await pageService.findAll({ "category.title": "faq", enabled: "1" })

  pages.value = items
}
```

The services use `assets/vue/services/baseService.js`, which sends the requests through the shared axios instance. A service function rejects when its request fails, so the component decides how to show the error.

## Migrating from Vuex

Vuex is not installed (from v3.1). The `vuex` and `vuex-map-fields` packages, `assets/vue/store/index.js` and its modules no longer exist. The build fails if a customized file still imports `vuex`. Before you update, replace in that file:

| Vuex | Replacement |
|------|-------------|
| `store.dispatch("page/findAll", params)` | `pageService.findAll(params)`, which returns `{ items, totalItems }` |
| `store.dispatch("<entity>/create", item)` and the other CRUD actions | The function of the service of that entity in `assets/vue/services/` |
| `store.getters["resourcenode/getResourceNode"]` | `resourceNode` of `useResourceNodeStore()` |
| `store.getters["security/..."]` | `useSecurityStore()` |

The file that is most often affected is a custom home page: see [Custom Vue Templates](../theming/twig-templates.md#custom-vue-templates).

## Composables

In addition to stores, `assets/vue/composables/` contains shared composition functions. Notable examples:

| File | Purpose |
|------|---------|
| `useFileManager.js` | File browser state and operations |
| `useTopbarLoggedIn.js` / `useTopbarNotLoggedIn.js` | Top-bar menu wiring |
| `useTopbarTour.js` | Guided tour for the top bar |
| `useDocumentCreate.js` / `useDocumentUpdate.js` / `useDocumentTemplates.js` | Document tool helpers |
| `useCertificateTags.js` | Certificate-template tag helpers |
| `sidebarMenu.js` | Sidebar navigation tree |
| `theme.js` | Theme loading and switching |
| `pluginRegion.js` | Plugin-injected UI region rendering |
| `userPermissions.js` | Permission checks for the current user |
| `notification.js` | Push notification helpers |
| `locale.js` | Locale detection and switching |
| `datatableList.js` / `datatableCreate.js` / `datatableUpdate.js` | Reusable datatable CRUD patterns |
| `useSocialInfo.js` / `useSocialMenuItems.js` | Social network helpers |
| `usePushSubscription.js` | Web Push subscription management |
| `upload.js` | File upload helpers |
| `useConfirmation.js` | Confirmation dialog helper |

Composables are also organized into feature subdirectories (`course/`, `session/`, `document/`, `calendar/`, `admin/`, `auth/`, `message/`, `skill/`, etc.). The full list is in `assets/vue/composables/`.
