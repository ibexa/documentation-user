---
description: Take a quick tour of the back office.
month_change: false
---

# User interface

## Top bar

At the top of the main screen you can see a top bar.

![Top bar](img/top_bar_all.png "Top bar")

Depending on your location within the back office, it can contain the following important features:

A\. Logo in the left corner, which is a direct link to the [dashboard](#dashboard)

B\. "Focus mode" badge which informs you that the [focus mode](#focus-mode) is on

C\. Global search field that allows you to [find content](../search/search_for_content.md) by checking all searchable fields

D\. Drop-down that changes the [site context](#site-context)

![Top bar with site context selector](img/top_bar.png "Top bar with site context selector")

E\. [Notification](notifications.md) icon that informs you about incoming assignments or requests, for example, when another user invites you to preview their work or when items are assigned for [your review](../content_management/workflow_management/editorial_workflow.md#review-queue)

F\. **Ask AI** button in the header that opens the chat with the AI assistant

G\. **AI button** in the down right corner that also opens the chat with the AI assistant

H\. App switcher in the top left corner (dots icon), which opens a panel with the group's products icons. This feature is available on both the login page and the dashboard.

![App switcher](img/app_switcher.png "App switcher")

When you click the app switcher icon, a side panel expands with the icons of the group's products, such as Cohesivo, Actito, Qualifio, Quable, and Raptor.  
Click a product icon to open the corresponding product's page.

I\. User avatar with a drop-down menu with access to [user settings](get_started.md#view-and-edit-user-profile)

### Site context

Site context is the currently selected website configuration that is used in the back office when you browse content and render [previews](preview_content_items.md).

In [multisite](multisite.md) installations, when you change the site context, it results in the [content tree](#content-tree) showing content items that belong to the selected website.
The appearance of content items can also change if they use different designs or languages depending on the [SiteAccess](multisite.md#siteaccess) settings.

## Dashboard

The first screen that you see after logging in is [Dashboard](dashboard.md).
It's the default dashboard and contains selected blocks.

![Dashboard](dashboard.png "Dashboard")

You can customize the dashboard by changing the blocks and the layout.
For more information, see [Work with dashboard](work_with_dashboard.md).

## Main menu

The main menu allows you to move between important sections of the application.

![Main menu](img/side_menu.png "Main menu")

After you log in, the sidebar navigation is expanded by default, so you can immediately see the available sections and their labels without having to select a module first.  

You can expand and collapse the sidebar by clicking the Collapse / Expand icon.
The sidebar remembers your preference (expanded or collapsed) and keeps that state as you navigate between tabs and sections in the back office.
When you log out and log in again, the sidebar is reset to the default expanded state.

Depending on the product edition and your [permissions](../permission_management/permission_system.md), the main menu may include, for example:

- **Content**, which gives you access to the content repository.
It lets you navigate the content tree, and, for example, create, edit, move, copy, or delete content.
- [[% include 'snippets/experience_badge.md' %]] [[% include 'snippets/commerce_badge.md' %]] **Sites**, which enables you to create and edit block-based pages and manage multiple websites.
- **Products**, which enables you to handle products presented on the website, including their specifications and pricing.
- **Admin**, which is the administration panel where you can manage, for example, Users, Sections, or permissions.

Under the **Content**, **Sites**, and **Products** sections, you can find a **Configuration** group with additional subsections related to each main area (such as **Product types**, **Content types**, or **Object states**).

## Content tree

Content tree is the place where you can navigate through all the content items in your application.
It is available in the back office and allows you to browse your content, move content items around, hide them, send them to trash, and perform other actions.

![Content tree in the menu](img/left_menu_tree.png "Content tree in the menu")

For more information, see [Content tree](content_tree.md).

## Content browser

During your work with [[= product_name =]] you might need to select content from the repository.
This happens, for example, when you want to move or copy a content item, embed an image, or link two content items.
In such cases, you use the **Content Browser**.

To access the **Content Browser**, go to the **Content** tab and select **Content structure** or **Media**.
Then, select a file you want to copy or move and click the corresponding button in the top right corner.
The Content Browser window opens, and you can select the new destination of the selected file or its copy.

![Content Browser](img/udw.png "Content Browser")

With the **Content Browser**, you can switch between the Grid, Panels and Tree views to navigate through the content of the website.
Depending on your permissions, you might be able to see the regular content, media, forms, site skeletons, and user accounts.
You can also use the **Content Browser** to search the repository for content, edit content, add content items to the Favourites list, and create new content when needed.

!!! note

    If you have administrator permissions, you can also view and manage user accounts and site skeletons in the **Admin** tab.

    For more information about users and permissions, see [Users](../permission_management/permissions_and_users.md).

    For more information about site skeletons, see [Site skeletons]([[= developer_doc =]]/multisite/site_factory/site_factory_configuration/#site-skeletons).

## Focus mode

Focus mode helps editors focus on information that is only relevant to their line of work and omit technical details that would distract.
It's enabled by default, after you log in.
If you need access to certain settings or technical details, you can [disable the focus mode](#disable-focus-mode) at any time.

<!--ARCADE EMBED START--><div style="position: relative; padding-bottom: calc(51.27314814814815% + 41px); height: 0; width: 100%;"><iframe src="https://demo.arcade.software/2YM6EhsN5eeohdLzYBpi?embed&embed_mobile=tab&embed_desktop=inline&show_copy_link=true" title="Search and focus mode" frameborder="0" loading="lazy" webkitallowfullscreen mozallowfullscreen allowfullscreen allow="clipboard-write" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; color-scheme: light;" ></iframe></div><!--ARCADE EMBED END-->

- **Dark theme for content tree**
: In areas where the content tree is displayed, for example, in **Content structure**, the tree is displayed on a dark background.

![Dark theme for content tree](img/FM_dark_content_tree.png "Dark theme for content tree")

- **Content item view**
: If you select a specific [SiteAccess](multisite.md#siteaccess) from the **Site context** drop-down list on the right side of the top bar and then browse content items in content tree, they're displayed in full view, with a limited set of actions available.
To display the content item details view with more actions, click **Exit full view**.

![Content item in full view](img/FM_content_item_full_view.png "Content item in full view")

!!! tip

    Even when you're out of the full view or not in Focus mode, you can still preview the content item in the **View** tab.

- **Different details view tabs**
: In Focus mode, the tabs in content item's detail view are different than the ones visible when it's disabled.
Additionally, they're displayed in different order to expose the ones that are more important from the editor's perspective.

![Content item tabs in Focus mode](img/FM_less_ci_tabs.png "Content item tabs in Focus mode")

- **Different columns available for selection**
: You can decide which columns are displayed in the **Sub-items** table, to adjust the view to your use case.
The list of columns available for selection is limited in Focus mode.

![Columns in Sub-items table](img/FM_subitems_column_list.png "Columns in Sub-items table")

### Disable Focus mode

Focus mode is enabled by default when you first log into [[= product_name =]], but you can toggle it in two places:

- in user settings

![Focus mode user setting](img/FM_user_settings.png "Focus mode user setting")

- in the drop-down menu on the right side of the top bar

![Focus mode switch](img/FM_switch.png "Focus mode switch")

## Help center [[% include 'snippets/lts-update_badge.md' %]]

If the Integrated help [LTS update]([[= developer_doc =]]/ibexa_products/editions/#lts-updates) has been configured in your application, you may notice that the ![Help center](about-info.png){.inline-image} icon appears at the bottom right of multiple screens.
Click it to access documentation, trainings, and other relevant resources straight from the back office.
Help center is also [another place]([[= developer_doc =]]/administration/admin_panel/system_information_admin_panel/) where you can check the [[= product_name =]] version that you're on.

![Help center](img/help_center.png "Help center")

Contents of the help center are contextual:

- If you are an [editor](editor.md) or [store manager](shop_manager.md) working in a production environment, help center contains links to user documentation, release notes and product roadmap highlights.
- If you are a developer whose task is to set up or extend the application, it additionally shows links to developer documentation, API references and the GraphQL console.

Help center can be [customized]([[= developer_doc =]]/administration/back_office/customize_integrated_help/) to fit the needs of your organization, for example, to include links to your internal style guides.

### Disable help center

Help center is enabled by default, but you can toggle it in [user settings](get_started.md#browsing).

### Dismiss help icon

It may happen that the help icon overlaps with other interface elements that you want to interact with.
In such case, hover over the help icon and click the X icon to dismiss it.
The help icon reappears when you reload the screen.

![Help obstructs UI](img/help_obstructs.png "Help obstructs UI")
