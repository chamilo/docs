# User Remote Services

The **User Remote Services** plugin gives users links to external services that need to know who they are. Each link adds the user's identity and a signed hash to the service URL, so the service can check that the request comes from Chamilo. The services appear in the left sidebar menu, and you choose which roles see each one (from v3.1).

## Setting Up the Plugin

1. In the [plugin manager](managing-plugins.md), find **User Remote Services**, then click **Install** and **Enable**.
2. Click **Configure** and enter a **Salt**: a long, random secret string. The plugin shows no service until a salt is set.
3. Save.

Until the plugin is enabled on the current URL and has a salt, its administration page shows a warning, and no service appears in the menu or opens. In a multi-URL setup, enable and configure the plugin on each URL that should show the services.

The configuration also has **hide links from the menu**. Set it to **Yes** to remove every service from the sidebar menu while keeping them usable through their direct URLs.

## Adding a Service

Open the plugin's administration page from the **Plugins** block of the administration dashboard, or go to `/plugin/UserRemoteService/admin.php`.

1. Under **Add remote service**, enter the **Service title**: the label of the menu entry.
2. Enter the **Service web site location (URL)**, which must start with `http://` or `https://`.
3. Under **Icon**, click the icon shown before the title in the menu. The globe is selected by default (from v3.1).
4. Under **Roles**, check the roles that may see the service. Leave every role unchecked to show it to all logged-in users (from v3.1).
5. Click **Add service to menu bar**.

The **Current services** table lists each service with its icon and its roles, or **All users** when it has none (from v3.1).

To change the icon of a service, click **Change icon** in its row, click another icon, then click **Save icon**. The icons come from a fixed list; a service added before this option existed keeps the globe until you change it (from v3.1).

## Choosing Who Sees a Service **v3.1**

A service with roles appears in the menu only for the users who hold one of those roles themselves. The role hierarchy does not apply here: a teacher does not see a service reserved to **Learner**, and an administrator does not see a service reserved to **Teacher**. Check every role that should see it, including **Administrator** if you want it in your own menu.

To change the roles of a service, click **Edit roles** in its row, check or uncheck the roles, then click **Save roles**.

Users who do not hold one of the roles are refused if they open the service's address directly. Administrators can open every service, so the **Open in iframe** and **Open redirect URL** links of the table always work for testing.

## What the Service Receives

Each service has two addresses:

* The menu entry opens the service inside a Chamilo page (an iframe), with the `username` and `hash` parameters added to its URL.
* The **URL to use in Chamilo to redirect user to the service** column shows a redirect address. You can use it in a link or a page, for example. It sends the user to the service with the `uid` (user ID) and `hash` parameters.

The service checks the hash with `password_verify($salt.$userId, $hash)` in PHP, where `$salt` is the salt you configured. When the service receives a `username`, it must first look up that user's ID.

## Removing a Service

Click the delete icon in the service's row and confirm. The service disappears from the menu of every user.
