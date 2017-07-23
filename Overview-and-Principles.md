## Why?

I've been working as a software engineer since the late 1990s, with my focus usually on the frontend. I've watched the evolution from simple web pages (compiled on the server and delivered to the client as almost totally static HTML) to software running in the client's browser, with the backend serving mostly as a data store and to expose an API.

Lagomorph is not intended to be a replacement or competitor for React, Angular, Backbone, or [insert trendy framework yet to be created]. The idea is to address some of the major problems I've seen repeatedly in almost 20 years as a front-end developer and architect, and to anticipate some of the new challenges front-end frameworks will face as SaaS continues to evolve, using the principles listed below.

## Principles

### Use what you want/need

Most frontend frameworks aim to create a holistic product that does everything for the developer. Apps can be said to be built "in Angular" or "in React;" interviewers will ask developers if they "know React" as if it was a language.

Lagomorph will offer an "App" class for creation of single-page apps (providing router, event bus, etc), but in general developers will be free to use as much or as a little as they want: to build a complete app, or as minimally as using one component on one in a set of diverse web pages.

### XHTML-based

Most frameworks introduce their own layout syntax (JSX, etc.) They view HTML as a problem needs to be fixed. Lagomorph uses completely normal, unexciting, standards-compliant XHTML.

`<div class="lagomorph-block">

	<div data-lagomorph-component="{
           "type": "list"
	}">
	</div>

</div>`

### Backend-agnostic/"Software first"

### Stackable components

### Multi-tenant friendly

### Offline-friendly

### CMS compatible

