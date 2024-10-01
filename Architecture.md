## Video walkthrough

Architecture walkthrough video: https://youtu.be/yGThvRorXtI

Timestamps:

* [00:00](https://www.youtube.com/watch?v=yGThvRorXtI&t=0s) Intro
* [00:31](https://www.youtube.com/watch?v=yGThvRorXtI&t=31s) How visual editing works
* [01:25](https://www.youtube.com/watch?v=yGThvRorXtI&t=85s) How Onlook understands your code
* [01:59](https://www.youtube.com/watch?v=yGThvRorXtI&t=119s) How to set up for your project
* [03:01](https://www.youtube.com/watch?v=yGThvRorXtI&t=181s) The Onlook app architecture
* [04:23](https://www.youtube.com/watch?v=yGThvRorXtI&t=263s) Directory structure
* [05:45](https://www.youtube.com/watch?v=yGThvRorXtI&t=345s) Other technical details 
* [06:48](https://www.youtube.com/watch?v=yGThvRorXtI&t=408s) Outro

Previous walkthrough video
* [Jul 10, 2024](https://youtu.be/kXHBlSX1aas)  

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
        ├── astro               > (Not officially supported)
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

## Hight-level overview

#### Visual editing

Onlook is technically a browser that points to your localhost running the app. It can manipulate the DOM like a Chrome Devtool, and all these changes are injected into the page through a CSS stylesheet or DOM manipulation. The changes are non-persistent until written to code. 

#### Write to code
To translate the changes to code, we inject an attribute into the DOM elements at build-time that points back to the code like a sourcemap. The attribute gives us the location of the code block, and the component scope [1]. We then find the code, parse it into an AST, inject the styles, then write it back. 

#### Framework support 
This technique is framework agnostic as we can swap in a different compiler for another framework[2]. It can work for any codebase as we’re just using open standards that don’t require any custom code. The code generated is written directly into your codebase, locally, so you can always take the output without being locked-in to the tool.


#### Actions
All the changes made are stored as actions. This allows them to be serialized, stored, and reproduced. We did it this way so eventually, we can introduce online collaboration or let an agent generate actions. To do this, we’d just need to serve the locally running page and resolve incoming actions.  



### How the canvas works

<img width="483" alt="Screenshot_2024-07-13_at_2 37 00_PM" src="https://github.com/user-attachments/assets/bb7ee0eb-e163-474a-a87c-12cf9b3d4a42">

### How auth works

We use Supabase for auth. When a Supabase token is found in `.env` or bundled into the env variables, we enable Supabase capabilities such as auth. 

When authentication starts, we open the OAuth page using the user's default browser. This redirects back to the electron app as the URL: `onlook://auth#params` wherein the params gives token access. We securely store these tokens and use them to access Supabase resources.

### How edits work
How edits happen between the DOM, and writing to code

Walkthrough video: https://youtu.be/aGUD9xS1XvA

Timestamps: 

* [00:00](https://www.youtube.com/watch?v=aGUD9xS1XvA&t=0s) Intro
* [00:15](https://www.youtube.com/watch?v=aGUD9xS1XvA&t=15s) Editing element 
* [00:56](https://www.youtube.com/watch?v=aGUD9xS1XvA&t=56s) How the edits work
* [02:10](https://www.youtube.com/watch?v=aGUD9xS1XvA&t=130s) Other details

<img width="905" alt="Screenshot 2024-10-01 at 5 23 08 PM" src="https://github.com/user-attachments/assets/e41e9c85-6516-4b40-9bc8-d7e8b5ceb1d3">

