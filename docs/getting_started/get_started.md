---
description: Get started with Cohesivo by logging in to the back office.
month_change: true
---

# Get started

[[= product_name =]] is a content management system (CMS) designed for developers and end-users alike.
It includes a web framework, APIs and a content repository.
It features a customizable user interface where you can work with the content, products, media, manage other functionalities, and administer the platform.

[[= product_name =]] provides advanced capabilities in such areas as:

- [content management](content_management.md)
- [product management](product_catalog.md)
- [customer management](customer_management.md)

It can be extended with the [[[= product_name_commerce_sdk =]]](../commerce/commerce.md) that helps manage an e-commerce presence.
The [[= product_name_commerce_sdk =]] is installed separately, so ask your administrator whether it's available in your installation.

!!! note "Installation"

    Only administrators can [install]([[= developer_doc =]]/getting_started/install_cohesivo/) [[= product_name =]].
    They should provide you with the address of the installation.

## Access the back office

To access the back office (or the user/editor interface), add `/admin` to the address provided by the administrator.
For example, if your website's URL is `www.my-site.com`, you enter the editing interface through `www.my-site.com/admin`.

If you're the administrator, use the login credentials that were set [during the installation process]([[= developer_doc =]]/getting_started/install_cohesivo/#create-a-database).

Otherwise, to log in, you must get your user credentials from the administrator, and enter them on the login screen.

![Login screen](img/login_form.png "Login screen")

### Login page features

The login page includes the following features:

- **App switcher panel**: On the left side of the login screen, you can see a panel with icons that let you switch between the pages of the different products in the group's ecosystem: Ibexa, Cohesivo, Actito, Qualifio, Quable, and Raptor.
Clicking a product's icon opens that product's page.
- **Support and documentation links**: At the bottom of the panel, you can find a link to the [Cohesivo documentation page](https://doc.ibexa.co/en/latest/) and a link to the [Support page](https://support.ibexa.co/login).

### Onboarding

When you log in to [[= product_name =]] for the first time, interactive product tours may appear if [Integrated help]([[= developer_doc =]]/administration/back_office/integrated_help/) is enabled in your installation.
This in-app walkthrough guides you through key features and helps you get started quickly.

You can complete each step of the onboarding tutorials, skip them entirely if you prefer to explore on your own, or restart them anytime from your [user settings](#view-and-edit-user-settings) under the **Browsing** section.

### View and edit user settings

To view and edit user settings, in the upper-right corner of the screen, click your avatar icon.
Then, from the drop-down menu, select **User settings**.

![User settings](img/user_settings.png "User settings")

Here you can [change your user password](get_started.md#change-the-password) and define your user preferences, such as preferred timezone, short and full date, and time format, or back office language.

#### Change the password

You can change your user [password]([[= developer_doc =]]/users/passwords/) at any time.
To do it, first, access your **User settings**, and go to **Account settings** tab.
Then, click **Change password**.

![Change password](img/change_password.png "Change password")

Fill in all the required fields and click **Save** to save changes.
When you change your password, you can see the password requirements displayed on the screen to ensure your new password meets the system's criteria.
Click **Discard** to reject your changes and return to the previous screen.

![Editing password](img/editing_password.png "Editing password")

#### Location

|Setting|Description|
|-------|-----------|
|Default currency|Sets the default currency used in the back office.|
|Toggle In-Context translation feature|Enables or disables integration with Crowdin to navigate the interface while translating.|
|User Time Zone|Sets time zone in the back office.|
|Short date and time format|Sets short date and time format used in the back office.|
|Full date and time format|Sets full date and time format used in the back office.|
|Language|Sets the default language used in the back office.|

#### Content authoring

|Setting|Description|
|-------|-----------|
|[Autosave draft every given period](content_versions.md#autosave)|Enables or disables autosaving drafts.|
|Seconds till next draft autosave|Sets time period for next autosave.|
|Enable character count in online editor|Enables or disables character count.|
|Automatically open block settings in builders|Enables or disables the behavior of blocks used in builders.|

#### Browsing

|Setting|Description|
|-------|-----------|
|Number of items displayed in the table|Sets the number of items displayed in sub-items.|
|Location preview|Enables or disables a thumbnail preview on the content tree.|
|Help center|Enables or disables the [help center](discover_ui.md#help-center). |
|Product tour|Enables or disables the [product tour onboarding](#onboarding) walkthroughs. |
|Product tour scenarios settings|Separate setting for each available product tour scenario. Allows you to mark each scenario as completed or reset its progress.|
|Side-by-side layout|Decides on which side of the screen the target language column should be displayed in the [side-by-side translation view](translate_content.md#side-by-side-translation-view). |
|Automatic translation for new items|Controls the behavior of the [**Create a new translation** modal](translate_content.md#add-translation). When activated, the **Use automatic translation** checkbox is selected and the default translation service for the language pair is preselected. Inactive when no automated translation services are defined. |

#### Mode

|Setting|Description|
|-------|-----------|
|Focus mode|Enables or disables the [focus mode](discover_ui.md#focus-mode).|

#### Dashboard

|Setting|Description|
|-------|-----------|
|Active dashboard|Sets which dashboard is displayed after you log in.|
