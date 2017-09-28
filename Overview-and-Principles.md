## Why?

I (Ryan Moore) have been working as a software engineer since the late 1990s, with my focus usually on the frontend. I've watched the evolution from simple web pages (compiled on the server and delivered to the client as almost totally static HTML) to software running in the client's browser, with the backend serving mostly as a data store and to expose an API.

**The ultimate goal is to completely eliminate the need for monolithic web apps**. Lagomorph will need only static assets and microservices. Pages will be static HTML. Javascript will do the work on the client, microservices will provide the API, and you simply won't need a central web app anymore. Serve your content from your own servers, from Amazon, from anywhere! No more DDOS because there's no central point to attack. As software grows to enterprise scale, hosting costs and deployment headaches associated with monoliths... won't.

Lagomorph is not intended to be a replacement or competitor for React, Angular, Backbone, or [insert trendy framework yet to be created]. "Frontend" and "Backend" are no longer distinct, because the work you do on the client determines the work you need (or don't need) to do on the server. **You can use any language and DB (or mix of languages and DBs) for your microservices, but Lagomorph will be a framework that optimizes performance and ease of development across the stack.**

## Principles

### Bottom up, not top down

Traditional "website" development involved creating a server-side app, which compiled and delivered mostly static html pages. Lagomorph aims to reverse this concept: The app is on the client, we think about it first. The backend provides it an API. This is critical because decisions that are seemingly "frontend" make a vast difference in performance on the backend and for the app as a whole. A crucial example: Delivering i18n keys from a microservice and caching them on the client machine can completely eliminate the very costly step of compiling templates or "pages" on the server!

### Use what you want/need

Most frontend frameworks aim to create a holistic product that does everything for the developer. Apps can be said to be built "in Angular" or "in React;" interviewers will ask developers if they "know React" as if it was a language.

Lagomorph will offer an "App" class for creation of single-page apps (providing router, event bus, etc), but in general developers will be free to use as much or as a little as they want: to build a complete app, or as minimally as using one component on one in a set of diverse web pages.

### XHTML-based

Most frameworks introduce their own layout syntax (JSX, etc.) They view HTML as a problem that needs to be fixed. Lagomorph uses completely normal, unexciting, standards-compliant XHTML. 

A simple example:

`<div data-lagomorph-component='{"type": "list"}'></div>`


Lagomorph "scans" the page and substitutes a component's template into the given space and creates a linked class. But until then, it's just HTML. Why?

1. HTML was designed to be a semantic description of what's on a page, and browsers (and other technologies) were built to interpret it. A valid semantic layout allows screenreaders and other similar technologies that "crawl" pages to work as intended. 
2. The user can see a complete page before any javascript has loaded. Components can have a loading state using only html and css.
3. There are already many many good ways to parse valid XHTML. Thus, right out of the box, a Lagomorph page is very friendly to add-on applications such as a CMS, generated documentation, and browser automation tests.
4. Today's hot framework is next year's embarrassing legacy code. Technologies change, but web browsers will probably never stop reading standards-compliant XHTML. You can integrate other technologies or abandon Lagomorph altogether without a massive re-write.

### Backend-agnostic/"Software first"

The traditional way of creating web pages involved backend developers creating a backend and a page skeleton. "Web developers" or even "web designers" would then make it pretty. Today, we have web apps that are essentially software running in a browser, and the backend provides an API.

However, it's still an extremely common occurrence for apps to break when a backend endpoint has changed without the frontend knowing. 

Lagomorph will make the "handshake" explicit. Endpoints, and contracts for what the frontend should expect from those endpoints, will be defined in a JSON file. Components can then refer to those endpoints and contracts with a level of abstraction in between. The advantages of this will be:

1) The endpoints JSON file can be shared by backend and frontend developers. If an endpoint changes to return unexpected data, a Lagomorph error will be thrown and there will be no back-and-forth trying to find the bug. The contract is abstracted from frontend code, so once the bug occurs, backend developers are free to fix it.
2) A common requirement is for non-technical end users to be able to build pages via a CMS. However, this often falls apart when a connection to the server is needed, because non-technical users cannot and should not be expected to write code to make JSON calls. Lagomorph abstracts this process so that an endpoint call and all it's accompanying logic can be chosen from a list of human-readable names, with no additional code needed.
3) Lagomorph components can be written to expect certain data names without any knowledge of the backend in which they will be used. For example, an ActiveUser component might have common properties like "first name," "last name," "profile image," and so on. The JSON layer takes care of mapping from the endpoint to this data structure, so the component can remain totally generic. (Obviously custom params may be needed, in which case the component can be extended by the end user).

We hope the end result of this will not only be a new way of coding, but a new way of thinking about SaaS applications, where the frontend is the software, and the backend serves as a completely decoupled API.

### Stackable components
Since components use generic param names, they are stackable. For example, a UserBio component might take an ActiveUser component as a parameter. The UserBio would be able to depend on a predictable set of data about the user. Additionally, a promise passed in from the ActiveUser would let the UserBio know to show a loading state until data was returned from the server.

### Multi-tenant friendly
A common problem in modern SaaS is multi-tenancy: Companies have many customers, each customer has unique configuration requirements, but the company cannot and should not deploy different code for each new customer.

Lagomorph will use JSON configuration to address this issue. Every component will have "coded-in" parameters expressed in JSON (either directly in HTML or referenced from a file). However, every parameter will be subject to being overridden by a per-customer overrides JSON file. The universality of JSON as a data format means data can be stored, delivered via AJAX, and even compiled to other programming languages as needed.

### Offline-friendly
As we move towards "software in a browser" and away from "web pages," users will more and more often want to use the software in the absence of an internet connection. Additionally, mobile connections may be unreliable or expensive. Lagomorph server calls will be configurable to be cacheable on the user's device, either as a first resort or a fallback in the event of failed call. Optionally, a component, could call a different endpoint to see if data has changed, before making an unnecessary call for data identical to that which is already cached.

As above, all of this logic will be encapsulated in base component code, configurable via JSON. and abstracted from the end user so it can be as simple as choosing options off a menu.

### CMS compatible
As noted above, the eventual goal is for Lagomorph to include a CMS for easy page editing by non-technical end users. This will take advantage of the natural parseability of semantic HTML, as well as the ease of converting user-defined JSON objects into lists of "safe" options which a non-technical end user can use a GUI to select.

