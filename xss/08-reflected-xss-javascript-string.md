# Reflected Cross-Site Scripting (XSS) into JavaScript String with Angle Brackets HTML-Encoded

## Objective

Exploit a reflected Cross-Site Scripting vulnerability in which user-controlled search input is reflected inside an existing JavaScript string.

The objective was to bypass the application's angle bracket HTML encoding, escape the JavaScript string context, and execute JavaScript in the browser using the `alert()` function.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a reflected XSS vulnerability in the application's search query tracking functionality.

The application accepts user-controlled input through its search functionality and reflects the submitted search term inside a JavaScript string within the HTTP response.

Although the application HTML-encodes angle brackets, this protection does not prevent an attacker from escaping the existing JavaScript string context.

By injecting a specially crafted single quote and JavaScript expressions, an attacker can terminate the existing string and introduce executable JavaScript.

The vulnerability demonstrates why output encoding must account for the actual context in which user-controlled data is reflected.

## Vulnerability

The vulnerability exists because user-controlled search input is embedded inside an existing JavaScript string without correctly preventing JavaScript string termination.

The application reflects the supplied search term inside JavaScript code.

The vulnerable context can be represented conceptually as:

```javascript
var searchTerm = 'USER_CONTROLLED_INPUT';
```

The application HTML-encodes angle brackets, but this does not protect the single-quoted JavaScript string from being terminated.

An attacker can exploit this by injecting a single quote to escape the existing string and introduce a JavaScript expression.

The attack follows this general flow:

```text
User-Controlled Search Input
          |
          v
   Server-Side Processing
          |
          v
 Reflected HTTP Response
          |
          v
 Existing JavaScript String
          |
          v
   String Context Breakout
          |
          v
 Injected JavaScript Expression
          |
          v
    JavaScript Execution
```

The vulnerability demonstrates that HTML encoding alone is insufficient when attacker-controlled data is reflected inside an executable JavaScript context.

## Exploitation Steps

### 1. Identify the reflection point

Opened the PortSwigger Web Security Academy lab and located the blog search functionality.

Submitted a random alphanumeric string through the search box to identify how the application handled the supplied input.

Enabled Intercept in Burp Suite Proxy and captured the resulting search request.

Forwarded the request and inspected the corresponding HTTP response.

Observed that the submitted search term was reflected inside a JavaScript string.

### 2. Inspect the JavaScript context

Examined the HTTP response and identified the surrounding JavaScript code containing the reflected search term.

Observed that the user-controlled input was placed inside an existing single-quoted JavaScript string.

The application HTML-encoded angle brackets, but the injection context remained vulnerable to single-quote manipulation.

This established that the correct approach was to escape the JavaScript string rather than attempt to inject a new HTML element.

### 3. Analyze the filtering mechanism

Experimented with different inputs to understand how the application handled special characters.

Identified that angle brackets were HTML-encoded.

However, the reflected data remained inside a JavaScript string, where a single quote could terminate the existing string.

This created an opportunity to introduce a JavaScript expression without requiring HTML tag injection.

### 4. Construct the XSS payload

Submitted the following payload through the search functionality:

```text
'-alert(1)-'
```

The payload uses a single quote to terminate the existing JavaScript string.

The first minus operator separates the terminated string from the injected `alert(1)` expression.

The second minus operator allows the expression to be followed by another string literal, preserving the surrounding JavaScript syntax.

This results in JavaScript execution when the reflected script is processed by the browser.

### 5. Verify JavaScript execution

Sent the modified search request through Burp Suite and inspected the response.

Right-clicked the search result and selected Copy URL.

Opened the copied URL directly in the browser.

The browser processed the reflected JavaScript containing the injected expression and executed `alert(1)`.

The successful execution demonstrated the reflected XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was insufficient context-aware output encoding when reflecting user-controlled input inside a JavaScript string.

Although the application HTML-encoded angle brackets, it failed to adequately protect the single-quoted JavaScript string context.

This allowed an attacker to terminate the existing string and introduce an executable JavaScript expression.

The application incorrectly relied on HTML encoding without considering the parsing rules of the JavaScript context.

## Impact

An attacker exploiting this type of reflected XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Manipulate application behavior through injected JavaScript expressions.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid embedding untrusted data directly inside executable JavaScript code.
- Apply context-aware output encoding appropriate for JavaScript string contexts.
- Use safe data transfer mechanisms, such as JSON serialization, instead of constructing JavaScript code using string concatenation.
- Treat all user-controlled search parameters as untrusted.
- Prefer separating application data from executable JavaScript.
- Apply strict input validation where appropriate.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.
- Review server-generated JavaScript for unsafe reflection of user-controlled data.

## Tools Used

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Repeater
- Browser Developer Tools
- PortSwigger Web Security Academy

## Skills Practiced

- Reflected XSS identification
- HTTP request and response analysis
- JavaScript string context analysis
- Single-quote injection
- JavaScript expression manipulation
- Context-aware output encoding analysis
- Understanding HTML encoding limitations
- XSS payload construction
- Browser-side JavaScript execution
- Burp Suite request manipulation

## Key Takeaways

- Reflected XSS can occur when user-controlled input is embedded inside executable JavaScript code.
- HTML encoding does not automatically protect JavaScript string contexts.
- Understanding the exact injection context is essential when identifying and exploiting XSS vulnerabilities.
- A single quote can terminate an existing single-quoted JavaScript string when it is not correctly escaped.
- JavaScript expressions can be constructed to execute code while preserving the surrounding syntax.
- Context-aware output encoding and separating data from executable code are essential defensive practices.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — Reflected XSS into a JavaScript string with angle brackets HTML encoded
