# DOM-Based Cross-Site Scripting (XSS) in innerHTML Using location.search

## Objective

Exploit a DOM-based Cross-Site Scripting vulnerability caused by the unsafe assignment of user-controlled URL parameters to JavaScript's `innerHTML` property.

The objective was to inject an HTML element containing an event handler and execute JavaScript in the browser using the `alert()` function.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a DOM-based XSS vulnerability in the application's blog search functionality.

The application retrieves the search query from the URL using `location.search` and dynamically inserts the extracted value into a page element through JavaScript's `innerHTML` property.

Since the application does not safely handle the supplied input before inserting it into the DOM, an attacker can inject HTML elements containing executable event handlers.

This allows attacker-controlled input to execute JavaScript in the browser.

## Vulnerability

The vulnerability exists in the interaction between an attacker-controlled JavaScript source and an unsafe DOM sink.

**Source:**

```javascript
location.search
```

**Sink:**

```javascript
element.innerHTML
```

The application retrieves the search parameter from the URL and uses it to dynamically modify the HTML contents of a page element.

The `innerHTML` property interprets the supplied value as HTML rather than plain text.

Because the application does not properly sanitize or encode the user-controlled input, an attacker can inject HTML markup into the affected element.

An injected image element with an invalid source can trigger its `onerror` event handler, resulting in JavaScript execution.

## Exploitation Steps

### 1. Identify the search functionality

Opened the PortSwigger Web Security Academy lab and identified the blog search functionality.

Entered a random alphanumeric string into the search box and clicked the Search button.

Observed that the search parameter was reflected in the resulting page.

### 2. Inspect the DOM

Opened Browser Developer Tools and inspected the dynamically generated page content.

Located the element displaying the search message and observed how the supplied search value was incorporated into the HTML.

This indicated that the application was processing user-controlled data on the client side.

### 3. Identify the source and sink

Inspected the client-side JavaScript responsible for displaying the search query.

Identified `location.search` as the source of the user-controlled input and `innerHTML` as the DOM sink receiving the value.

The vulnerability flow can be represented as:

```text
User-Controlled Search Parameter
              |
              v
        location.search
              |
              v
      JavaScript Processing
              |
              v
       element.innerHTML
              |
              v
       HTML Interpretation
              |
              v
        DOM-Based XSS
```

This confirmed that the application was inserting untrusted URL data into the DOM without appropriate protection.

### 4. Construct the XSS payload

Used the following payload in the search functionality:

```html
<img src=1 onerror=alert(1)>
```

The payload introduces an image element with an invalid `src` value.

When the browser attempts to load the image, the loading failure triggers the `onerror` event handler.

The event handler executes the JavaScript expression `alert(1)`.

### 5. Verify JavaScript execution

Entered the crafted payload into the search box and clicked Search.

The application processed the supplied value through the vulnerable `innerHTML` assignment.

The browser interpreted the injected image element as HTML. The invalid image source triggered its `onerror` handler, executing `alert(1)`.

The successful JavaScript execution demonstrated the DOM-based XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was the unsafe use of JavaScript's `innerHTML` property with attacker-controlled data.

The application retrieved user-controlled information from `location.search` and inserted it directly into the DOM.

Since `innerHTML` parses supplied content as HTML, the absence of appropriate output encoding or sanitization allowed injected markup to be interpreted by the browser.

The application failed to distinguish between trusted HTML content and untrusted user input.

## Impact

An attacker exploiting a DOM-based XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Redirect users to attacker-controlled destinations.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid assigning untrusted data directly to `innerHTML`.
- Use safer DOM APIs such as `textContent` when inserting plain text.
- Use appropriate HTML sanitization libraries when user-submitted HTML must be supported.
- Apply context-aware output encoding.
- Treat URL parameters and other client-side input as untrusted.
- Avoid dynamically constructing HTML using attacker-controlled strings.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.
- Review client-side JavaScript for unsafe sources and sinks.

## Tools Used

- Burp Suite Community Edition
- Browser Developer Tools
- Browser Inspector
- PortSwigger Web Security Academy

## Skills Practiced

- DOM-based XSS identification
- Source-to-sink analysis
- Understanding `location.search`
- Identifying unsafe DOM sinks
- JavaScript `innerHTML` analysis
- Dynamic HTML manipulation
- HTML injection
- Event-handler-based JavaScript execution
- XSS payload construction
- Browser DOM inspection

## Key Takeaways

- DOM-based XSS occurs when client-side JavaScript processes attacker-controlled data and passes it to an unsafe sink.
- `location.search` is a potential source of attacker-controlled input because URL query parameters can be manipulated.
- The `innerHTML` property interprets supplied content as HTML rather than plain text.
- Injected HTML elements can trigger JavaScript execution through event handlers such as `onerror`.
- The HTML parsing behavior of different DOM sinks must be understood when testing XSS vulnerabilities.
- Using `textContent` instead of `innerHTML` for plain text is an important defensive practice.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — DOM XSS in innerHTML sink using source location.search
