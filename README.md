# Tina.JS

Tina.JS is a small vanilla JavaScript framework for single-page apps. It maps URL hashes to page components, renders them in a shared layout, and lets each component attach event listeners after rendering.

## Run the demo

With Git and Python 3 installed, clone the repository and start a local static server.

```sh
git clone https://github.com/LingMyat/Tina.JS.git
cd Tina.JS
python3 -m http.server --bind 127.0.0.1 8080
```

Open `http://127.0.0.1:8080/` and try the navigation links. The browser runs the JavaScript directly and loads Tailwind CSS from a CDN for demo styling.

| Page | URL hash | What to try |
| --- | --- | --- |
| Home | `#/` | Open the default page. |
| About | `#/about` | Switch pages while keeping the shared navigation. |
| Data Binding | `#/data-binding` | Type in the field to update the text below it. |

## How it works

1. The HTML page provides the `#app` mount point and loads Tina before the JavaScript entry module. [`index.html`](index.html)
2. The entry module creates `new Tina(Layout)`, registers routes with `app.route(routers)`, and calls `app.start()`. [`app.js`](app.js)
3. On startup and whenever the URL hash changes, Tina creates the component for the matching path. It puts the HTML returned by `render()` inside the shared layout and calls the component’s optional `bind()` method after mounting. [`js/tina.js`](js/tina.js)

The router uses exact path matches and defaults to `/` when the hash is empty. The route table stores paths such as `/about`. Navigation links add the `#` prefix. [`js/routes/router.js`](js/routes/router.js)

## Add a page

Create `js/components/contact.js` with a class that returns HTML from `render()`.

```js
export default class ContactComponent {
    render() {
        return "<h1>Contact</h1>";
    }
}
```

Import the component at the top of `js/routes/router.js`.

```js
import ContactComponent from "../components/contact.js";
```

Add `{ path: "/contact", component: ContactComponent }` to the exported `routers` array. Open `http://127.0.0.1:8080/#/contact` to try it. To show the page in the shared navigation, add `<li><a href="#/contact">Contact</a></li>` to the list. [`js/layout.js`](js/layout.js)
