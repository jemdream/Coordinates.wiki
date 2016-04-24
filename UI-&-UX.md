# Universal Windows Platform Application

## Design

- https://msdn.microsoft.com/en-us/windows/uwp/layout/design-and-ui-intro

## UI

Typical UWP App cointains of navigation elements, commands and content. Examples of navigation elements include tabs and pivots, hyperlinks, and nav panes. Command elements initiate actions, such as manipulating, saving, or sharing content. Examples of command elements include button and the command bar. Content elements display the app's content. For a painting app, the content might be a drawing; for a news app, the content might be a news article.

### Responsive design techniques

| Technique | Description |
| :--------------- | :-------- |
| Reposition | You can alter the location and position of app UI elements to get the most out of each device. In this example, the portrait view on phone or phablet necessitates a scrolling UI because only one full frame is visible at a time. |
| Resize | You can optimize the frame size by adjusting the margins and size of UI elements. This could allow you, as the example here shows, to augment the reading experience on a larger screen by simply growing the content frame.     |
| Reflow | By changing the flow of UI elements based on device and orientation, your app can offer an optimal display of content. For instance, when going to a larger screen, it might make sense to switch larger containers, add columns, and generate list items in a different way. |
| Reveal | You can reveal UI based on screen real estate, or when the device supports additional functionality, specific situations, or preferred screen orientations. |
| Replace | This technique lets you switch the user interface for a specific device size-class or orientation. In this example, the nav pane and its compact, transient UI works well for a smaller device, but on a larger device tabs might be a better choice. |
| Re-architect | You can collapse or fork the architecture of your app to better target specific devices. In this example, going from the left device to the right device demonstrates the joining of pages. |

### Navigation

| In a hierarchy | As peers |
| :------------- | :------------- |
| Pages are organized into a tree-like structure. Each child page has only one parent, but a parent can have one or more child pages. To reach a child page, you travel through the parent. | Pages exist side-by-side. You can go from one page to another in any order. |
| ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/nav/nav-pages-hiearchy.png) | ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/nav/nav-pages-peer.png) |

A typical app will use both arrangements, with some portions being arranged as peers and some portions being arranged into hierarchies.

![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/nav/nav-hybridstructure.png.png)


**When to use which arrangement?**

| Hierarchy | Peers |
| :------------- | :------------- |
| You expect the user to traverse the pages in a specific order. Arrange the hierarchy to enforce that order. | The pages can be viewed in any order. |
| There is a clear parent-child relationship between one of the pages and the other pages in the group. | The pages are clearly distinct from each other and don't have an obvious parent/child relationship. |

When there are more than 7 pages in the group, it might be difficult for users to understand how the pages are unique or to understand their current location within the group. If you don't think that's an issue for your app, go ahead and make the pages peers. Otherwise, consider using a hierarchical structure to break the pages into two or more smaller groups. (A hub control can help you group pages into categories.)


**Peer-to-peer navigation elements**

| Navigation element | Description |
| :------------- | :------------- |
| Tabs and pivot ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/nav/nav-tabs-sm-300.png) | Displays a persistent list of links to pages at the same level. Use tabs/pivots when: there are 2-5 pages or you expect users to switch between pages frequently. |
| Nav pane ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/nav/nav-navpane-4page-thumb.png)![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/nav/nav-tabs-sm-300.png) | Displays a list of links to top-level pages. Use a navigation pane when: you don't expect users to switch between pages frequently or you want to conserve space at the expense of slowing down navigation operations or the pages exist at the top level. |


**Hierarchical navigation elements**

| Navigation element | Description |
| :------------- | :------------- |
| Hub ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/higsecone-hub-thumb.png) | A hub is a special type of navigation control that provides previews/summaries of its child pages. Unlike the navigation pane or tabs, it provides navigation to these child pages through links and section headers embedded in the page itself. Use it when you expect that users would want to view some of the content of the child pages without having to navigate to each one. |
| Master/details ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/higsecone-masterdetail-thumb.png) | Displays a list (master view) of item summaries. Selecting an item displays its corresponding items page in the details section. Use it when you expect users to switch between child items frequently or you want to enable the user to perform high-level operations, such as deleting or sorting, on individual items or groups of items, and also want to enable the user to view or update the details for each item.|

### Commands

Using the right elements for the right interactions can mean the difference between an app that feels intuitive to use and one that seems difficult or confusing. The Universal Windows Platform (UWP) provides a large set of command elements, in the form of controls, that you can use in your app. Here's a list of some of the most common controls and a summary of the interactions they enable.

| Category | Elements | Interaction |
| :-- | :-- | :-- |
| Buttons | Button | 	Triggers an immediate action, such as sending an email, confirming an action in a dialog, submitting form data. |
| Date and time pickers | calendar date picker, calendar view, date picker, time picker | Enables the user to view and modify date and time info, such as when entering a credit card expiration date or setting an alarm. |
| Lists | drop-down list, list box, list view and grid view | Presents items in a interactive list or a grid. Use these elements to let users select a movie from a list of new releases or manage an inventory. |
| Predictive text entry | Auto-suggest box | Saves users time when entering data or performing queries by providing suggestions as they type. |
| Selection controls | check box, radio button, toggle switch | Lets the user choose between different options, such as when completing a survey or configuring app settings. |

**Commands on the right surface**

| Surface | Description |
| :---- | :----- |
| App canvas (content area) ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/content-area.png) | If a command is critical and is constantly needed for the user to complete the core scenarios, put it on the canvas (the content area of your app). Because you can put commands near (or on) the objects they affect, putting commands on the canvas makes them easy and obvious to use. However, choose the commands you put on the canvas carefully. Too many commands on the app canvas takes up valuable screen space and can overwhelm the user. If the command won't be frequently used, consider putting it in another command surface, such as menu or the command bar's "More" area. |
| Command bar ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/controls-appbar-icons-200.png) | Command bars provide users with easy access to actions. You can use a command bar to show commands or options that are specific to the user's context, such as a photo selection or drawing mode. |
| Menus and context menus ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/controls-contextmenu-singlepane.png) | Context menus are for the following types of commands and command scenarios: contextual actions on text selections, such as Copy, Cut, Paste, Check Spelling, and so on, commands for an object that needs to be acted upon but that can't be selected or otherwise indicated and showing clipboard commands as well as custom commands. |
| Dialog controls ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/controls-dialog-twobutton-200.png) | Dialogs are modal UI overlays that provide contextual app information. In most cases, dialogs block interactions with the app window until being explicitly dismissed, and often request some kind of action from the user. Dialogs can be disruptive and should only be used in certain situations. | 
| Flyout ![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/controls-flyout-default-200.png) | A lightweight contextual popup that displays UI related to what the user is doing. Use a flyout to: show a menu, detail about an item or ask the user to confirm an action without blocking interaction with the app. Flyouts can be dismissed by tapping or clicking somewhere outside the flyout. |

### Content

There are three main content scenarios:

- **Consumption**: A primarily one-way experience where content is consumed. It includes tasks like reading, listening to music, watching videos, and photo and image viewing.
- **Creation**: A primarily one-way experience where the focus is creating new content. It can be broken down into making things from scratch, like shooting a photo or video, creating a new image in a painting app, or opening a fresh document.
- **Interactive**: A two-way content experience that includes consuming, creating, and revising content.

**Consumption-focus apps**

Content elements receive the highest priority in a consumption-focused app, followed by the navigation elements needed to help users find the content they want. Examples of consumption-focused apps include movie players, reading apps, music apps, and photo viewers.

**Creation-focused apps**

Content and command elements are the most import UI elements in a creation-focused app: command elements enable the user to create new content. Examples include painting apps, photo editing apps, video editing apps, and word processing apps.

**Apps with interactive content**

In an app with interactive content, users create, view, and edit content; many apps fit into this category. Examples of these types of apps include line of business apps, inventory management apps, cooking apps that enable the user to create or modify recipes.
![](https://i-msdn.sec.s-msft.com/en-us/windows/uwp/layout/images/collaboration-tool/uap-collaboration-tabphone-700.png)

These sort of apps need to balance all three UI elements:
- Navigation elements help users find and view content. If viewing and finding content is the most important scenario, prioritize navigation elements, filtering and sorting, and search.
- Command elements let the user create, edit, and manipulate content.
General recommendations for apps with interactive content:
- It can be difficult to balance navigation, content, and command elements when all three are important. If possible, consider creating separate screens for browsing, creating, and editing content, or providing mode switches.

More about UI on [this page](https://developer.microsoft.com/en-us/windows/design/layout).

## UX

### UX control and patterns

* Animations
* App settings and data
* Controls and patterns
* Custom user interactions
* Files, data, and connectivity
* Globalization and localization
* Help and instructions
* Identity and security
* Launch, suspend, and resume
* Layout and scaling
* Maps and location
* Text and input
* Tiles and notifications

For guidelines for controls and patterns open [the link](https://msdn.microsoft.com/en-us/library/windows/apps/dn611856.aspx).

More infomration about guidelines for custom user interactions [here](https://msdn.microsoft.com/en-us/library/windows/apps/dn611861.aspx).