
# DOM-Based Cross-Site Scripting (XSS) in document.write Using location.search

## Objective

Exploit a DOM-based Cross-Site Scripting vulnerability caused by the unsafe use of JavaScript's `document.write()` function with attacker-controlled data obtained from the `location.search` URL source.

The objective was to break out of the existing HTML attribute context, inject an executable HTML element, and trigger JavaScript execution using the `alert()` function.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a DOM-based XSS vulnerability in the application's search query tracking functionality.

The application retrieves the search query from the browser's URL using `location.search` and passes the extracted value to JavaScript's `document.write()` function.

The supplied input is dynamically written into the page inside an image's `src` attribute.

Since the application does not safely handle the supplied input before writing it into the HTML document, specially crafted input can escape the existing attribute and introduce new HTML elements.

## Vulnerability

The vulnerability involves an unsafe flow between a user-controlled source and a dangerous DOM sink.

**Source:**
```javascript
location.search
```

**Sink:**
```javascript
document.write()
```

The application processes the search query and dynamically inserts it into an HTML image element.

The resulting HTML contains the user-controlled value within the image's `src` attribute.

Because the input is not appropriately encoded for this HTML attribute context, an attacker can terminate the existing attribute and inject additional HTML markup.

This allows an attacker-controlled SVG element with an event handler to execute JavaScript in the browser.

## Exploitation Steps

### 1. Identify the search functionality

Opened the PortSwigger lab and identified the search functionality available on the page.

Submitted a random alphanumeric string through the search box to observe how the application processed user-controlled input.

### 2. Inspect the rendered HTML

After submitting the search query, inspected the corresponding HTML element using Browser Developer Tools.

Observed that the submitted search value appeared inside an image element's `src` attribute.

This provided an indication that the application was dynamically inserting the search query into the HTML document.

### 3. Identify the source and sink

Analyzed the client-side processing responsible for the search query tracking functionality.

Identified that the application obtained user-controlled data from `location.search` and passed it to `document.write()`.

This established the source-to-sink flow:

```text
URL Query Parameter
        |
        v
location.search
        |
        v
JavaScript Processing
        |
        v
document.write()
        |
        v
Dynamic HTML Insertion
        |
        v
DOM-Based XSS
```

### 4. Construct the XSS payload

Crafted the following payload:

```html
"><svg onload=alert(1)>
```

The payload was submitted through the search functionality.

The double quotation mark terminates the existing `src` attribute, while the greater-than character closes the image element.

The injected SVG element contains an `onload` event handler that executes JavaScript when the element is loaded.

### 5. Verify JavaScript execution

Submitted the crafted search input and observed the browser's response.

The injected SVG element was interpreted as HTML, and its `onload` event handler executed the `alert(1)` function.

The successful JavaScript execution demonstrated the DOM-based XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was the unsafe use of JavaScript's `document.write()` function with attacker-controlled data.

The application retrieved user-controlled information from `location.search` and inserted it directly into an HTML document without appropriate context-aware output encoding.

This allowed the supplied input to escape its intended HTML attribute context and introduce executable markup.

## Impact

An attacker exploiting a DOM-based XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information available to JavaScript within the application's origin.
- Display malicious content or conduct phishing attacks.
- Redirect users to attacker-controlled destinations.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid using `document.write()` with untrusted user-controlled data.
- Prefer safe DOM manipulation methods such as `textContent` when inserting plain text.
- Use appropriate DOM element creation and property assignment instead of dynamically constructing HTML strings.
- Apply context-aware output encoding before inserting data into HTML attributes or other executable contexts.
- Validate URL parameters according to their expected format and purpose.
- Treat all URL parameters and other client-side input as untrusted.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.

## Tools Used

- Browser Developer Tools
- Browser Inspector
- PortSwigger Web Security Academy

## Skills Practiced

- DOM-based XSS identification
- Source-to-sink analysis
- Understanding `location.search`
- Identifying unsafe DOM sinks
- JavaScript `document.write()` analysis
- HTML attribute context analysis
- HTML tag breakout techniques
- SVG-based event handler execution
- XSS payload construction
- Browser DOM inspection

## Key Takeaways

- DOM-based XSS can occur when client-side JavaScript processes untrusted data and passes it to unsafe DOM sinks.
- `location.search` is a potential source of attacker-controlled input because URL query parameters can be manipulated.
- `document.write()` can introduce vulnerabilities when untrusted data is dynamically inserted into HTML.
- Understanding the existing HTML context is essential when constructing an XSS payload.
- Breaking out of an HTML attribute can allow an attacker to inject additional elements and event handlers.
- Safe DOM manipulation and context-aware output encoding are important defenses against DOM-based XSS.

---

**Status:** ✅ Solved
  
