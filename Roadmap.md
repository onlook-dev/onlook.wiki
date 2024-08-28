## V0 Features
The main goal for Version 0 is to support basic editor functionality, allowing users to create and edit projects with ease. Some of the new features added in this version are:
### New feature additions

#### Onboarding
* [Detect if user does not have Onlook plugin](https://github.com/onlook-dev/onlook/issues/117)
* [Welcome pop-up for new users](https://github.com/onlook-dev/onlook/issues/72)

#### Editing capabilities
* [Insert, move and delete elements](https://github.com/onlook-dev/onlook/issues/172)
* [Support for hot keys](https://github.com/onlook-dev/onlook/issues/152)
* [Undo and redo task history](https://github.com/onlook-dev/onlook/issues/61)
* [Toolbar UI for Editor](https://github.com/onlook-dev/onlook/issues/98)
#### Layers and Components
* [Copy and paste selected components](https://github.com/onlook-dev/onlook/issues/171)
* [Navigation UI for layers](https://github.com/onlook-dev/onlook/pull/78)
* [Drag and drop elements in the canvas](https://github.com/onlook-dev/onlook/issues/157)
* [Multi-select and edit components](https://github.com/onlook-dev/onlook/issues/173) 
* [Support frame resizing](https://github.com/onlook-dev/onlook/issues/71)

#### Code Support
* Read code from application
* Write code to application

#### Frameworks
* [Onlook for Windows](https://github.com/onlook-dev/onlook/issues/143)
* [Support for Remix](https://github.com/onlook-dev/onlook/issues/46)
* [Support for Astro](https://github.com/onlook-dev/onlook/issues/41)

### Bug Fixes
* [Recompute DOM on new object insertion](https://github.com/onlook-dev/onlook/issues/183)
* [Persist layer detection after writing to code](https://github.com/onlook-dev/onlook/issues/151)
* [Component unselected after writing to code](https://github.com/onlook-dev/onlook/issues/185)
* [Developer mode displayed on app open](https://github.com/onlook-dev/onlook/issues/156)

## V1 Features
V1 will focus on improving Onlook's onboarding experience and adding advanced editing functionalities

### New Features
#### Onboarding
* Interactive tutorial for onboarding new users
* Support importing projects

#### Editing capabilities
* Additional CSS feature support
* Hide and expand layers on click
* Support for reading, creating and deleting color variables
* [Display dimensions for selected component](https://github.com/onlook-dev/onlook/issues/97)
* [Detecting fit dimensions](https://github.com/onlook-dev/onlook/issues/101)

<!--
## Large Miletones

### Browser
  * [X] Show browser websites
  * [X] Navigation
  * [ ] Add protocols  
  * [ ] Auth

### Editor
  * [X] Select elements
    * [ ] Multi-select
  * [X] Edit element style
    * [ ] Autolayout
    * [ ] Hover states
    * [ ] Checkpoints
  * [ ] History
    * [ ] Undo 
    * [ ] Redo
  * [ ] Edit text
  * [ ] Structural changes
    * [ ] Insert
    * [ ] Delete
    * [ ] Move

### Variables
  * [ ] Read style from variables
  * [ ] Get variables from stylesheet

### Code
  * [X] Read code block
  * [X] Translate to code
  * [X] Write to file

### Collaboration
  * [ ] Teams
  * [ ] Liveblocks

### Components
  * [ ] Show avaiable elements

### Project
  * [ ] Local persistence
  * [ ] Cloud sync

## Specific improvements
* [ ] Overlay should be React components
   1. Easier to add UI and functionalities on top such as toolbar
   2. Add drag to resize
* [ ] Explore using WebContentsView instead of WebViews tag
    1. WebViews are not officially supported by Electron
    2. Not being part of the DOM makes WebContentsView unattractive but gives more control. 
    3. [See docs here](https://www.electronjs.org/docs/latest/tutorial/web-embeds) -->