# Reflected Cross-Site Scripting (XSS) into HTML Attribute with Angle Brackets HTML-Encoded

## Objective

Exploit a reflected Cross-Site Scripting vulnerability in which user-controlled search input is reflected inside a quoted HTML attribute.

The objective was to bypass angle bracket HTML encoding by escaping the existing attribute context, injecting an event handler, and executing JavaScript using the `alert()` function.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a reflected XSS vulnerability in the application's blog search functionality.

The application accepts user-controlled input through its search functionality and reflects the submitted value inside a quoted HTML attribute.

Although the application HTML-encodes angle brackets, it does not properly prevent quotation marks from being used to escape the existing attribute context.

This allows an attacker to introduce a new HTML event-handler attribute without injecting an entirely new HTML element.

By injecting an `onmouseover` event handler, an attacker can execute JavaScript when the user moves the mouse pointer over the affected element.

## Vulnerability

The vulnerability exists because the application reflects untrusted search input inside an HTML attribute without correctly preventing attribute breakout.

The application encodes angle brackets (`<` and `>`), preventing the direct injection of new HTML tags.

However, quotation marks are not adequately handled in the reflected attribute context.

This allows the existing attribute value to be terminated and a new event-handler attribute to be introduced.

The attack follows this general flow:

```text
User-Controlled Search Input
          |
          v
   Server-Side Processing
          |
          v
 Reflected HTML Response
          |
          v
 Existing Quoted Attribute
          |
          v
 Attribute Context Breakout
          |
          v
 Injected Event Handler
          |
          v
    JavaScript Execution
```

The vulnerability demonstrates that HTML-encoding angle brackets alone is insufficient to prevent XSS when attacker-controlled data is reflected inside an HTML attribute.

## Exploitation Steps

### 1. Identify the reflection point

Opened the PortSwigger Web Security Academy lab and located the blog search functionality.

Submitted a random alphanumeric string through the search box to identify how the application processed user-controlled input.

Enabled Intercept in Burp Suite Proxy and captured the resulting search request.

Forwarded the request and inspected the corresponding HTTP response.

Observed that the submitted search value was reflected inside a quoted HTML attribute.

### 2. Analyze the HTML attribute context

Inspected the reflected response and examined the surrounding HTML structure.

Identified that the supplied search value appeared inside an existing quoted attribute.

Observed that angle brackets were HTML-encoded by the application.

This prevented direct HTML tag injection but did not stop the use of quotation marks to terminate the existing attribute value.

### 3. Identify the filtering weakness

Experimented with special characters to understand how the application processed the reflected input.

Identified that the application encoded angle brackets but allowed quotation marks to affect the surrounding HTML attribute context.

This created an opportunity to escape the existing attribute and introduce a new event handler.

### 4. Construct the XSS payload

Submitted the following payload through the search functionality:

```text
"onmouseover="alert(1)
```

The payload uses the double quotation mark to terminate the original attribute value.

The `onmouseover` attribute is then introduced with the JavaScript expression `alert(1)` as its event-handler content.

The browser interprets the injected event handler as part of the existing HTML element.

No additional HTML tag is required.

### 5. Verify JavaScript execution

Sent the modified request and inspected the resulting reflected HTML response.

Right-clicked the search result and selected Copy URL.

Opened the copied URL in the browser and moved the mouse pointer over the injected element.

The `onmouseover` event handler executed and triggered the `alert(1)` function.

The successful JavaScript execution demonstrated the reflected XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was insufficient context-aware output encoding when reflecting user-controlled input inside an HTML attribute.

Although the application encoded angle brackets, it failed to prevent quotation marks from terminating the existing attribute value.

This allowed an attacker to introduce an additional event-handler attribute containing executable JavaScript.

The application incorrectly relied on partial character encoding instead of properly protecting the complete HTML attribute context.

## Impact

An attacker exploiting this type of reflected XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Manipulate application behavior through injected event handlers.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

The injected `onmouseover` event also means that the demonstrated payload requires the affected element to receive a mouseover event.

## Mitigation

- Apply context-aware output encoding when inserting user-controlled data into HTML attributes.
- Encode quotation marks and other special characters according to the output context.
- Prefer safe templating mechanisms with automatic contextual output encoding.
- Avoid constructing HTML using string concatenation with untrusted input.
- Treat all user-controlled search parameters as untrusted data.
- Use appropriate input validation where necessary.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.
- Review reflected input locations for unsafe HTML attribute handling.

## Tools Used

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Repeater
- Browser Developer Tools
- PortSwigger Web Security Academy

## Skills Practiced

- Reflected XSS identification
- HTTP request and response analysis
- HTML attribute context analysis
- Context-aware output encoding analysis
- Attribute breakout techniques
- Event-handler injection
- Understanding HTML-encoded angle brackets
- XSS payload construction
- Browser event handling
- Burp Suite request manipulation

## Key Takeaways

- Reflected XSS can occur even when an application HTML-encodes angle brackets.
- Understanding the exact context in which user-controlled input is reflected is essential when testing for XSS.
- Quotation marks can be used to escape an existing quoted HTML attribute when they are not properly encoded.
- New event-handler attributes can be injected without introducing an entirely new HTML element.
- The `onmouseover` event can trigger JavaScript when the pointer moves over an affected element.
- Partial character encoding is not a substitute for context-aware output encoding.
- Proper HTML attribute encoding is essential for preventing attribute-based XSS.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — Reflected XSS into attribute with angle brackets HTML-encoded
