Progressive enhancement is a way of building websites and applications. It’s based on the idea that you should start by making your page work with just HTML, before adding anything else like CSS and JavaScript. Using progressive enhancement means users will be able to do what they need to do if any part of the stack fails. 

---

## What will be done server-side, what will be done client-side?
During login or registration, information is entered on the client side. The server-side checks this information, and sends a response if something is not entered correctly. When everything has been entered correctly, the server-side also sends a response that all went well. The code is being explained [here](https://github.com/ninadepina/bloktech/wiki/component#javascript).

![](https://user-images.githubusercontent.com/89778503/163061639-872ea5f6-9860-4352-a119-e27aa9013908.png)
![](https://user-images.githubusercontent.com/89778503/163061645-88aae9c1-62b3-46ee-8bb4-e3d196574609.png)

---

## Are you going to use web API's on the client to enhance the user experience?
`API is the acronym for Application Programming Interface, which is a software intermediary that allows two applications to talk to each other. A web API as the name suggests, is an API over the web which can be accessed using HTTP protocol. [[MuleSoft](https://www.mulesoft.com/resources/api/what-is-an-api)]`

### Web APIs I **might** want to use:
<dl>
    <dt>HTML Drag and Drop API (dropping images in register/signup)</dt>
    <dd>Enables applications to use drag-and-drop features in browsers.</dd>
    <dt>Geolocation API (filtering by distance)</dt>
    <dd>Allows the user to provide their location to web applications.</dd>
    <dt>Resize Observer API (resizing window)</dt>
    <dd>Provides a performant mechanism by which code can monitor an element for changes to its size.</dd>
</dl>

### Web API I **actually** used:
```javascript
// history Web API
back_button.addEventListener("click", () => {
    history.back();
});
```
`history.back()` or `history.go(-1)` causes the browser to move back one page in the session history. This is great to implement if you have a page that can be accessed from multiple places and you want the user to go back to the page they came from (and not a page you chose). If there is no previous page, `history.back()` does nothing.

---

## What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?
Elements like registering or signing in won't be able without Javascript. The main look of the app will still be the same, as this is mainly built with HTML and CSS.
