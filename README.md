# SemCenter
Group (family) collaboration apps: both front-end and back-end
"Sem" is a short of "семья" in Russian, which stands for "family".

Below you can find a yet-to-do documentation of the projected functionality.

## Back-End
Uses SQLite to store all the data, big files are stored by links.
Uses ConvoLib and a remotely-accessible message adapter over mTLS connection (with a pre-shared key).

## Front-End
Truly multi-platform, from Windows desktop to AndroidTV screensaver, Windows desktop will be the starting point. )
Android app (not screensaver) would be next.
Uses ConvoLib with 2 adapters: UI and local storage, the latter will be syncing remote data to SQLite db on the local device to help surviving
internet service interruption. Some settings (like overriding the relationship naming) are also stored locally.

## Components
### Hierarchy (genealogy) tree
Used to add persons and establishing relationships between them. Can also be used as an org chart. Presented as a graph with grouping of nodes.

### Group view
Main view for initiating actions on each group's member. Presented as a tree list of persons with buttons of actions attached, and also a list
of tasks visible on the lower level. More than one group can be established, visible only to its members.

### Contacts and chat
Just a view to add/organize all possible contacts of a person, only editable here, view-only in other components thereafter. Chat is quite simplified,
only accessible in-app, not encrypted, e.g. a chat of children to prepare a birthday present for their mom.

### Group (family) organizer
A list of group's (family) tasks assigned to a single or multiple members, with timestamps of origination and projected/actual execution,
in a calendar or plain list view. Can be set as secret (default), so only the persons originating and receiving it can see one. Public
(to the group) tasks can then be observed in the aforementioned TV screensaver. )

Mainly shopping lists, so a cost is attributed to each task. Although can be used for punishment tasks as well. )
On the other hand, task can be a richmd document https://pthom.github.io/imgui_rich_md/document.html, and serve like a hometask, for example.

### Media center
Basically a hierarchy tree of the links to files stored on the local/remote server(BE), with ability to create new levels of hierarchy and uploading the files.
All type of files can be viewed by an external component (except photos, which are to be viewed inline), and are just cached on the local device for
some period of time and/or disk usage extent.

Same richmd addition: this can be a local wiki for sensitive data not accessible from the internet.

### Group (shared) budget
A list of incomes/spenditures for each group member, can be linked to a shopping list, and also a manual entry is allowed, with custom category.
Basically for graphing/filtering/accounting functionality of the group/family.

### Passwords/keys
Pieces of secret data that need to be shared among the group, or personal members passwords (KeePass replacement).
Envelope encryption is used to store (similar to PGP).
