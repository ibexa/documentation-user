---
description: Use the Audience targeting block to display content based on a visitor's audiences.
edition: experience
month_change: true
---

# Audience targeting block

The Audience targeting block is a [Page Builder](../../content_management/create_edit_pages.md#page-builder-interface) block that displays a content variant based on the [audiences](audiences.md) a visitor belongs to.

[Audience targeting block](../img/audience_targeting_block.png)

## Multi-audience configuration

The Audience targeting block lets you assign multiple audiences to a single content item in one configuration.

Each variant in the block is configured with:

- one or more audiences
- the content item to display when a visitor matches

If a visitor belongs to multiple audiences, the first matching variant in the configured order is used.
Each variant targets specific audiences.
An audience group selected for one variant cannot be selected for another, so its rules aren't overwritten.

## Configure Audience targeting block

To configure an Audience targeting block:

1. In the **Properties** tab, under **Content matching priority rules**, click **Select content**, choose the content item or items, and confirm your selection. The selected content is listed with its name, type, and size. Hover over its name to see a preview.
1. Click **Select audience** next to the content. The selection window lists audience groups under **Results**, with the number of audiences in each group.
   ![Select audience](../img/select_audience.png)
1. Select one or more groups or individual audiences. The selection banner shows the selected groups or audiences. If more than one is selected, click the arrow next to the number to expand the list. Use **X** next to an item to remove it, or **Clear all** to clear the selection.
   ![Audience targeting block with selected audiences](../img/audience_targeting_selected.png)
1. Click **Add** to confirm.
1. To add more variants, click **Add** and repeat the previous steps.
1. Optionally, under **Fallback content**, click **Select content** to choose content for visitors who don't match a variant. Fallback content is then visible to all other audiences.
1. Click **Save and close**.
   ![Audience targeting block - selecting content and audience](../img/audience_targeting_block.png)

## Preview the page for an audience

To preview the page for a specific audience, click **Visibility** in the Page Builder top bar and select **Defined**.
Choose an audience from the list, or use the search bar and **Group** filter to find one.
To return to the default view, select **Anonymous user (Default)**.
Click **Save and close** to apply the preview, or **Discard** to leave without applying it.

![Previewing a page for a given audience](../img/visibility_page_builder.png)

## Permissions

Audience evaluation takes content permissions into account.
The system checks if the visitor can access the content for each audience.

If a visitor belongs to multiple audiences:

- the system checks audiences in the configured order
- the system checks the next matching audience if the visitor cannot access the content for the first one
- the system stops when it finds content the visitor can access

If a visitor belongs to only one audience and cannot access the associated content, the system shows the [fallback content](#fallback-content).

## Fallback content

Fallback content is rendered:

- if a visitor belongs to only one audience and the associated content is not accessible
- whenever no accessible content variation can be displayed across all audiences the visitor belongs to
- if a visitor doesn't belong to any of the configured audiences

You can find the fallback selector at the bottom of the configuration screen.

![Fallback content settings](../img/fallback_content.png)

Fallback content is optional.
If you don't select it, the block appears empty to visitors who don't match a variant.
