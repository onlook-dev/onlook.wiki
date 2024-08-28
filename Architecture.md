## Video walkthrough
Architecture walkthrough video: https://youtu.be/kXHBlSX1aas

Timestamps:
* [00:00](https://www.youtube.com/watch?v=kXHBlSX1aas&t=0s) Intro
* [00:30](https://www.youtube.com/watch?v=kXHBlSX1aas&t=30s) High-level architecture
* [01:50](https://www.youtube.com/watch?v=kXHBlSX1aas&t=110s) Directory structure
* [02:37](https://www.youtube.com/watch?v=kXHBlSX1aas&t=157s) Plugins and Preprocessors - How Onlook traces code
* [04:35](https://www.youtube.com/watch?v=kXHBlSX1aas&t=275s) Example plugin for Babel
* [05:30](https://www.youtube.com/watch?v=kXHBlSX1aas&t=330s) Example plugin usage in demo
* [06:12](https://www.youtube.com/watch?v=kXHBlSX1aas&t=372s) Electron app directory structure

## High-level architecture

Typical electron architecture with an extra web view that holds the users' page

<img width="898" alt="Studio Architecture" src="https://github.com/onlook-dev/studio/assets/31864905/992a01ec-b1e2-4ba7-8816-f8e5a7a405bf">

## Directory structure
```
app ────┐                       > Onlook app
        |
        ├─┬ electron            
        | |
        │ ├─┬ main              > Main Node process
        │ │ └─── index           
        | |
        │ └─┬ preload           > Injected scripts
        |   |
        │   └─── browserview    > React front-end entry point
        |   |
        │   └─── webview        > The window inside of canvas
        |
        └─┬ src                 > React front-end
          ├── routes           
          └── lib              


demos ──┐                       > Demo projects with Onlook setup for supported frameworks
        │     
        ├── babel               
        ├── next               
        ├── astro               > (Not officially supported
        ├── remix             
        └── webpack             


plugins ┐                       > Plugin library to instrument projects
        │     
        ├── babel 
        └── next

docs ────                       > Docs React app

cli ─────                       > Npx script for setup

backend ─                       > Supabase backend


```

## Technical details

#### Visual editing

Onlook is technically a browser that points to your localhost running the app. It can manipulate the DOM like a Chrome Devtool, and all these changes are injected into the page through a CSS stylesheet or DOM manipulation. The changes are non-persistent until written to code. 

#### Write to code
To translate the changes to code, we inject an attribute into the DOM elements at build-time that points back to the code like a sourcemap. The attribute gives us the location of the code block, and the component scope [1]. We then find the code, parse it into an AST, inject the styles, then write it back. 

#### Framework support 
This technique is framework agnostic as we can swap in a different compiler for another framework[2]. It can work for any codebase as we’re just using open standards that don’t require any custom code. The code generated is written directly into your codebase, locally, so you can always take the output without being locked-in to the tool.


#### Actions
All the changes made are stored as actions. This allows them to be serialized, stored, and reproduced. We did it this way so eventually we can introduce online collaboration or letting an agent generate actions. To do this, we’d just need to serve the locally running page and resolve incoming actions.  
