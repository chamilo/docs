# Plugin Architecture

## Plugin Location

Plugins are stored in `public/plugin/`. Each plugin has its own directory:

```
public/plugin/
├── Bbb/                    # BigBlueButton integration
├── Zoom/                   # Zoom integration
├── Onlyoffice/             # OnlyOffice document editing
├── XApi/                   # xAPI/Tin Can
├── ...                     # bundled plugins ship under public/plugin/
```

## Plugin Structure

A typical plugin directory contains:

```
public/plugin/MyPlugin/
├── plugin.php              # REQUIRED — assigns $plugin_info
├── install.php             # Installation script
├── uninstall.php           # Uninstallation script
├── index.php               # Region rendering entry point (if applicable)
├── admin.php               # Admin interface (optional)
├── lang/                   # Translation files (locale codes: en_US.php, fr_FR.php, …)
├── src/
│   ├── MyPluginPlugin.php        # Main plugin class (extends Plugin)
│   ├── Entity/                   # Doctrine entities (auto-discovered)
│   ├── Repository/               # Doctrine repositories
│   └── EventSubscriber/          # Symfony event subscribers (auto-registered)
├── templates/              # Twig templates
└── resources/              # CSS/JS assets
```

## Plugin Class

Each plugin extends the `Plugin` base class (`public/main/inc/lib/plugin.class.php`) and follows the singleton pattern:

```php
class MyPluginPlugin extends Plugin
{
    protected function __construct()
    {
        $settings = ['api_key' => 'text', 'enabled' => 'boolean'];
        parent::__construct('1.0', 'Author Name', $settings);
    }

    public static function create(): static
    {
        static $instance = null;
        return $instance ??= new static();
    }
}
```

### Key Class Properties

| Property | Type | Effect |
|----------|------|--------|
| `$isCoursePlugin` | bool | Registers the plugin as a course tool |
| `$isAdminPlugin` | bool | Adds an admin interface page |
| `$isMailPlugin` | bool | Integrates with the mail system |
| `$addCourseTool` | bool | Adds an icon to the course homepage |
| `$course_settings` | array | Legacy per-course configuration fields; modern form sections use a registered Symfony extension |

## Plugin Lifecycle

1. **Installation** — The admin activates the plugin, which runs `install.php`
2. **Configuration** — Settings are defined and managed through the admin panel; stored in `access_url_rel_plugin` (supports multi-tenant)
3. **Execution** — The plugin injects content into display regions or reacts to platform events
4. **Deactivation** — The plugin is disabled but its data is preserved
5. **Uninstallation** — Runs `uninstall.php` to clean up data and tables

## Display Regions

Plugins inject HTML into 18 predefined regions of the Vue frontend by overriding `renderRegion()`:

```php
public function renderRegion(string $region): string
{
    if ('footer_left' !== $region) {
        return '';
    }
    return '<p>My Plugin footer content</p>';
}
```

Available regions: `content_bottom`, `content_top`, `course_tool_plugin`, `footer_center`, `footer_left`, `footer_right`, `header_center`, `header_left`, `header_main`, `header_right`, `login_bottom`, `login_top`, `main_bottom`, `main_top`, `menu_administrator`, `menu_bottom`, `menu_top`, `pre_footer`.

## Symfony Integration

### Event Subscribers

Files ending in `EventSubscriber.php` placed inside `src/EventSubscriber/` are auto-registered via `PluginEventSubscriberPass`. They implement `EventSubscriberInterface` and react to events defined in `src/CoreBundle/Event/Events.php`.

Because the plugin class (`MyPluginPlugin`) is not a Symfony service, it cannot be autowired into the subscriber constructor. Use the `create()` singleton instead:

```php
class MyPluginEventSubscriber implements EventSubscriberInterface
{
    private MyPluginPlugin $plugin;

    public function __construct()
    {
        $this->plugin = MyPluginPlugin::create();
    }
}
```

### Sidebar Menu Entries **v3.1**

A plugin can add entries to the left sidebar menu by listening to `Events::SIDEBAR_MENU_BUILD` (`chamilo.event.sidebar_menu_build`). When a logged-in user loads a page, the sidebar calls `GET /sidebar-menu/plugin-items`. That endpoint dispatches a `SidebarMenuBuildEvent` for the current user and returns the entries the subscribers added. They appear after the core plugin entries (Shop, RSS, etc.) and before **Agenda**.

```php
use Chamilo\CoreBundle\Event\Events;
use Chamilo\CoreBundle\Event\SidebarMenuBuildEvent;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

final class MyPluginEventSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [Events::SIDEBAR_MENU_BUILD => 'onSidebarMenuBuild'];
    }

    public function onSidebarMenuBuild(SidebarMenuBuildEvent $event): void
    {
        $plugin = MyPluginPlugin::create();

        // The subscriber runs whether the plugin is enabled or not: check it yourself.
        if (!$plugin->isEnabled()) {
            return;
        }

        $event->addItem([
            'label' => $plugin->get_lang('MyEntry'),
            'url' => '/plugin/MyPlugin/index.php',
            'icon' => 'mdi-puzzle-outline',
        ]);
    }
}
```

The subscriber decides who sees each entry: `$event->getUser()` returns the current user. Showing an entry only hides a link, so the page it leads to must make the same check.

An entry accepts these keys, and `addItem()` throws an `InvalidArgumentException` for any other key or invalid value:

| Key | Required | Value |
|-----|----------|-------|
| `label` | Yes | Plain text, already translated. It is shown as text, never as HTML. |
| `url` | Unless `items` is given | A path on the platform starting with `/`, or an `http://` or `https://` URL. Other schemes (`javascript:`, `data:`), `//host` and URLs with a backslash or whitespace are refused. |
| `icon` | No | An MDI class such as `mdi-web`. Defaults to a puzzle piece for an entry, and an arrow for a sub-entry. |
| `items` | No | Sub-entries, with the same keys except `items`: the menu shows one level of sub-entries. |

If a subscriber throws, the endpoint logs the error and returns the entries added until then, so the rest of the sidebar still works. Because subscribers are registered from the class map, run `composer dump-autoload` (or `composer install`) after adding a new `*EventSubscriber.php` file, then clear the cache.

The User Remote Services plugin (`public/plugin/UserRemoteService/src/EventSubscriber/`) is a complete example, with per-role visibility.

### Doctrine Entities

Doctrine entities placed in `src/Entity/` are auto-discovered by `PluginEntityPass`. Use PHP 8 attributes for mapping. The namespace must follow `Chamilo\PluginBundle\{PluginName}`. Use unique table name prefixes (e.g., `my_plugin_*`) to avoid collisions.

### PluginHelper Service

For accessing plugin state from core Symfony services, inject `PluginHelper` rather than instantiating the plugin class directly:

```php
use Chamilo\CoreBundle\Helpers\PluginHelper;

class SomeService
{
    public function __construct(private readonly PluginHelper $pluginHelper) {}

    public function doSomething(): void
    {
        if ($this->pluginHelper->isPluginEnabled('MyPlugin')) {
            $value = $this->pluginHelper->getPluginSetting('MyPlugin', 'api_key');
        }
    }
}
```

Available methods:

| Method | Purpose |
|--------|---------|
| `isPluginEnabled(string $name): bool` | Check if a plugin is installed and active for the current access URL |
| `loadLegacyPlugin(string $name): ?object` | Instantiate and return the plugin singleton |
| `getPluginSetting(string $name, string $key): mixed` | Read a single plugin setting value |
| `getPluginOverrides(string $name): array` | Get `plugin.yaml` overrides (defaults + access-URL-specific) for a plugin |

### Course settings extensions

For the modern Chamilo 3.1 course form, register a Symfony service implementing `CourseSettingsPluginInterface` with the `chamilo.course_settings_plugin` tag. The shared registry resolves integration state, sections, values, validation and persistence; the existing course settings API and Vue form remain the entry point. External plugin services can be registered in `config/plugin.yaml` and must be autoloadable. See [Per-Course Settings](course-tool-plugins.md#modern-symfony-course-settings-extensions-31) for an example and validation steps. Do not add plugin-specific branches to `CourseSettingsManager` for standard extensions.

## Core File References

| File | Purpose |
|------|---------|
| `public/main/inc/lib/plugin.class.php` | Plugin base class |
| `public/main/inc/lib/plugin.lib.php` | Plugin manager |
| `src/CoreBundle/Entity/Plugin.php` | Plugin Doctrine entity |
| `src/CoreBundle/Helpers/PluginHelper.php` | PluginHelper service |
| `src/CoreBundle/Event/Events.php` | Event constants |
| `public/plugin/HelloWorld/` | Minimal example plugin |
| `public/plugin/TopLinks/` | Simple example plugin |
