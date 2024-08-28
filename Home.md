![brand](https://github.com/user-attachments/assets/1246746f-b2e8-4695-9b06-d58eb811ab75)

1. <a href="#what">What Is Onlook?</a>
1. <a href="#purpose">What Is Onlook For?</a>
1. <a href="#problem">What Problem Does Onlook Solve?</a>
1. <a href="#principles">What Design Principles Underlie Hystrix?</a>
1. <a href="#how">How Does Hystrix Accomplish Its Goals?</a>

<a name="what" />

## What Is Onlook?

Onlook is an open-sourced desktop app that lets you visually edit your locally running React app, then write your changes back to code in real-time. 

Onlook lets you visually develop UI while fully owning your code. There are other visual builders out there, but they either require you to upload your code to the cloud or have a super lengthy setup process. Onlook runs locally, deterministically, and only needs a single line config change (npx onlook) to work.

<a name="purpose" />

## What Is Onlook For?

With Onlook you can:
* Visually edit your React app like a design tool
* Write the changes into code in real-time
* Work with your existing project with no migration
* Run all your code securely, locally

<a name="problem" />

## What Problem Does Onlook Solve?

Write code for UI is tedious. This is why no-code tool exist. The problem is that no-code tools all have the following issues:
1. Try to own your codebase
2. Make you migrate
3. Write bad code that you can't use

With Onlook:
1. Your code never leaves your machine
2. You don't need to migrate 
3. You get code you can use

<a name="principles" />
## What Design Principles Underlie Onlook?

Onlook works by:
* Editing your UI in the browser, all changes are ephemeral in the DOM. Similar to Chrome Devtool.
* Injecting a tracker at build time to tie the changes from the DOM back to where it is in code.
* Use standard parsers to parse the code, inject the changes, and serialize it back.

<a name="how" />

## What's next?

Now that we’ve built the core engine, we can start doing more visual builder features, fulfilling the “Webflow” part of our mission such as:
* Detecting CSS variables in the page and letting you use them as “design tokens” in the UI.
* Duplicating a page and A/B testing designs before committing to code.
* Creating new components directly in the canvas.
* Creating a front-end project from scratch using Onlook.
