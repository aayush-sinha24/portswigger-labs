# DOM-Based Cross-Site Scripting (XSS) in jQuery Selector Using a hashchange Event

## Objective

Exploit a DOM-based Cross-Site Scripting vulnerability caused by the unsafe use of jQuery's `$()` selector function with attacker-controlled data obtained from the browser's `location.hash` property.

The objective was to inject a malicious HTML element through the URL fragment, trigger a `hashchange` event without requiring direct user interaction, and execute the browser's `print()` function.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a DOM-based XSS vulnerability on the application's homepage.

The application uses jQuery to implement an automatic scrolling feature that allows users to navigate to specific blog posts.

The title of the target blog post is obtained from the URL fragment using `window.location.hash`.

Whenever the hash value changes, a JavaScript event handler executes and uses jQuery's `$()` selector function to locate the corresponding blog post.

Since the application incorporates the URL fragment directly into a jQuery selector without safely handling the supplied input, an attacker can inject malicious HTML into the selector.

An attacker can exploit this behavior by delivering a specially crafted iframe that changes its URL fragment after the page loads, triggering the vulnerable `hashchange` event and executing JavaScript.

## Vulnerability

The vulnerability exists in the unsafe interaction between a user-controlled URL fragment and jQuery's selector function.

The application registers a `hashchange` event handler on the browser window.

The vulnerable logic follows this pattern:

```javascript
$(window).on('hashchange', function() {
    var post = $('section.blog-list h2:contains(' +
        decodeURIComponent(window.location.hash.slice(1)) + ')');

    if (post) {
        post.get(0).scrollIntoView();
    }
});
```

The application uses the following source and sink:

**Source:**

```javascript
window.location.hash
```

**Sink:**

```javascript
$()
```

The `location.hash` property retrieves the fragment portion of the current URL.

The application removes the leading `#` character using `slice(1)` and decodes the remaining value using `decodeURIComponent()`.

The resulting value is concatenated into a jQuery selector and passed to `$()`.

Since attacker-controlled data is incorporated into the selector without appropriate validation, specially crafted HTML can be interpreted through jQuery's selector functionality.

This creates a DOM-based XSS vulnerability.

## Exploitation Steps

### 1. Identify the vulnerable functionality

Opened the PortSwigger lab homepage and inspected its client-side behavior.

Identified that the application contained a blog listing with an automatic scrolling feature.

The application used the URL fragment to identify a particular blog post and automatically scroll to its heading.

### 2. Inspect the client-side JavaScript

Opened Browser Developer Tools and inspected the JavaScript responsible for handling URL fragment changes.

Identified the following event handler:

```javascript
$(window).on('hashchange', function() {
    var post = $('section.blog-list h2:contains(' +
        decodeURIComponent(window.location.hash.slice(1)) + ')');

    if (post) {
        post.get(0).scrollIntoView();
    }
});
```

Observed that the application used:

- `window.location.hash` to retrieve user-controlled URL fragment data.
- `decodeURIComponent()` to decode the fragment.
- jQuery's `$()` function to construct a selector using the supplied value.
- The `hashchange` event to execute the vulnerable code whenever the URL fragment changed.

This established the source-to-sink relationship.

### 3. Understand the injection mechanism

The important weakness was the direct concatenation of attacker-controlled data into a jQuery selector.

Instead of treating the supplied fragment strictly as text, the application passed the constructed string to jQuery's `$()` function.

This allowed specially crafted HTML to be interpreted through the vulnerable selector operation.

However, directly visiting a URL containing the malicious fragment was not sufficient for the intended exploit delivery.

The vulnerable event handler needed to execute after the target page had loaded.

### 4. Construct the iframe exploit

Opened the exploit server available through the PortSwigger lab banner.

In the exploit server's Body section, inserted the following iframe payload:

```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

Replaced `YOUR-LAB-ID` with the actual lab hostname.

The payload uses an iframe to load the vulnerable application.

The `onload` event executes after the iframe has loaded.

The expression:

```javascript
this.src += '<img src=x onerror=print()>'
```

Appends the injected HTML to the URL fragment.

This changes the iframe's hash value and triggers the `hashchange` event inside the loaded application.

The vulnerable event handler then processes the modified fragment through the jQuery selector.

### 5. Trigger JavaScript execution

Saved the exploit using the Store option on the PortSwigger exploit server.

Selected View exploit to verify that the injected payload executed successfully.

When the iframe loaded, its `onload` handler modified the URL fragment.

The resulting hash change triggered the vulnerable jQuery event handler.

The injected image element caused an image-loading error, which triggered its `onerror` event handler and executed:

```javascript
print()
```

The browser's print functionality was successfully invoked, demonstrating JavaScript execution.

### 6. Deliver the exploit to the victim

Returned to the exploit server.

Selected Deliver exploit to victim to send the crafted iframe-based exploit to the lab's simulated victim.

The lab confirmed successful completion after the required `print()` function was triggered in the victim's browser.

## Root Cause

The primary root cause was the unsafe construction of a jQuery selector using attacker-controlled URL fragment data.

The application retrieved the hash value from `window.location.hash` and directly concatenated it into a selector passed to jQuery's `$()` function.

The application also exposed this vulnerable operation through a `hashchange` event handler.

Because the application did not safely handle the supplied data, attacker-controlled HTML could be interpreted through the jQuery selector functionality.

The absence of proper input handling and safe DOM manipulation resulted in DOM-based XSS.

## Impact

An attacker exploiting this type of DOM-based XSS vulnerability may be able to:

- Execute arbitrary JavaScript in a victim's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access information exposed to client-side JavaScript.
- Trigger browser-side functionality without requiring the victim to interact directly with the malicious URL.
- Conduct phishing attacks or manipulate application navigation.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid passing untrusted input directly into jQuery's `$()` selector function.
- Do not construct selector strings through direct concatenation of user-controlled data.
- Use safer DOM APIs such as `document.querySelector()` with appropriately validated selectors.
- When searching for text content, retrieve and compare text values instead of constructing selectors from untrusted input.
- Validate URL fragments according to their expected format.
- Treat `location.hash` and other browser-controlled URL components as untrusted data.
- Use a maintained and updated version of jQuery.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.
- Review event handlers that process attacker-controlled URL values.

## Tools Used

- Browser Developer Tools
- Browser Inspector
- PortSwigger Web Security Academy
- PortSwigger Exploit Server
- Browser iframe and event handling

## Skills Practiced

- DOM-based XSS identification
- Source-to-sink analysis
- Understanding `window.location.hash`
- JavaScript `hashchange` event analysis
- jQuery selector vulnerability analysis
- HTML injection through jQuery
- Event-driven XSS exploitation
- Iframe-based exploit construction
- Automatic browser event triggering
- Exploit server configuration and delivery
- Browser-side JavaScript execution

## Key Takeaways

- DOM-based XSS can occur when URL fragment data is passed unsafely into JavaScript libraries such as jQuery.
- The `location.hash` property is a potential source of attacker-controlled input.
- jQuery's `$()` function can become a dangerous sink when its input contains attacker-controlled HTML.
- The `hashchange` event can provide a mechanism for automatically triggering vulnerable client-side code.
- An iframe can be used to load a vulnerable page and modify its fragment after loading.
- The `onload` and `onerror` event handlers can be chained to demonstrate JavaScript execution without direct interaction with the vulnerable page.
- Safe selector construction and proper validation of untrusted data are essential for preventing DOM-based XSS.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — DOM XSS in jQuery selector sink using a hashchange event
