## Video walkthrough

Architecture walkthrough video: https://youtu.be/mqZGNsjmdpw

Timestamps:
1. Overview:
* [00:00](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=0s) Intro
* [00:15](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=15s) What is Onlook
* [1:37](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=97s) Directory structure

2. Electron:
* [2:09](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=129s) Electron architecture
* [3:11](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=191s) Electron Node server

3. React app:
[* 3:34](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=214s) React Browser window
* [5:44](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=344s) React app
* [6:14](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=374s) Routing
* [7:07](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=427s) Editor page

4. Webview:
* [9:12](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=552s) Webview
* [11:23](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=683s) Webview script

5. Updating style:
* [13:14](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=794s) How update style works - Concept
* [14:08](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=848s) How update style works - Code
* [16:08](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=968s) Update style action
* [18:42](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=1122s) How update style writes to code

6. AI Chat:
* [24:43](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=1483s) AI Chat demo
* [26:44](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=1604s) Conversations
* [29:21](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=1761s) Prompting
* [30:38](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=1838s) Resolving the stream response

7. Conclusion 
* [32:41](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=1961s) Closing
* [33:36](https://www.youtube.com/watch?v=mqZGNsjmdpw&list=PLeFyWJaeto-90M99tTL9nP8r-lGbd46Cc&index=4&t=2016s) Contact me with any questions

Previous walkthrough video
* [Aug 28th, 2024](https://youtu.be/yGThvRorXtI)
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

