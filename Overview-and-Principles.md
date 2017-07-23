## Why?

I've been working as a software engineer since the late 1990s, with my focus usually on the frontend. I've watched the evolution from simple web pages (compiled on the server and delivered to the client as almost totally static HTML) to software running in the client's browser, with the backend serving mostly as a data store and to expose an API.

Lagomorph is not intended to be a replacement or competitor for React, Angular, Backbone, or [insert trendy framework yet to be created]. The idea is to address some of the major problems I've seen repeatedly in almost 20 years as a front-end developer and architect, and to anticipate some of the new challenges front-end frameworks will face as SaaS continues to evolve, using the principles listed below.

## Principles

### Use what you want/need

Most frontend frameworks aim to create a holistic product that does everything for the developer. Apps can be said to be built "in Angular" or "in React;" interviewers will ask developers if they "know React" as if it was a language.

Lagomorph will offer an "App" class for creation of single-page apps (providing router, event bus, etc), but in general developers will be free to use as much or as a little as they want: to build a complete app, or as minimally as using one component on one in a set of diverse web pages.

### XHTML-based

Most frameworks introduce their own layout syntax (JSX, etc.) They view HTML as a problem needs to be fixed. Lagomorph uses completely normal, unexciting, standards-compliant XHTML. 

A simple example:


`<div class="lagomorph-block">`
	`<div data-lagomorph-component="{`
           `"type": "list"`
	`}">`
	`</div>`
`</div>`


Lagomorph "scans" the page and substitutes a component's template into the given space and creates a linked class. But until then, it's just HTML. Why?

1. HTML was designed to be a semantic description of what's on a page, and browsers were built to interpret it. A valid semantic layout allows screenreaders and other similar technologies that "crawl" pages to work as intended. 
2. The user can see a complete page before any javascript has loaded. Components can have a loading state using only html and css.
3. There are already many many good ways to parse valid XHTML. Thus, right out of the box, a Lagomorph page is very friendly to add-on applications such as a CMS, generated documentation, and browser automation test.
4. Today's hot framework is next year's embarrassing legacy code. Technologies change, but web browsers will probably never stop reading standards-compliant XHTML. You can integrate other technologies or abandon Lagomorph altogether without a massive re-write.

### Backend-agnostic/"Software first"

### Stackable components

### Multi-tenant friendly

### Offline-friendly

### CMS compatible

