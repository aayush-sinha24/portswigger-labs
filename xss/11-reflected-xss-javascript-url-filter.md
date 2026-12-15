# Reflected Cross-Site Scripting (XSS) in a JavaScript URL with Some Characters Blocked

## Objective

Exploit a reflected Cross-Site Scripting vulnerability in a JavaScript URL context by bypassing character restrictions imposed by the application.

The objective was to execute the JavaScript `alert()` function with the string `1337` included somewhere in the alert message.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a reflected XSS vulnerability in the application's Back to Blog navigation functionality.

The application generates a Back to Blog link using a JavaScript URL.

The URL contains a JavaScript `fetch()` call that sends analytics information to the server. The current page URL, including user-controlled query parameters, is incorporated into the request body.

The application reflects user-controlled input into this JavaScript URL without safely handling the resulting executable context.

However, the application applies character restrictions in an attempt to prevent XSS attacks.

These restrictions prevent straightforward JavaScript payloads from being used.

To exploit the vulnerability, it is necessary to construct a payload using JavaScript language features such as arrow functions, exception handling, the `onerror` event handler, and implicit string conversion.

## Vulnerability

The vulnerability exists because user-controlled URL parameters are reflected inside an executable JavaScript URL.

The Back to Blog link uses a `javascript:` URL containing a `fetch()` request.

The relevant JavaScript structure can be represented as:

```javascript
javascript:fetch('/analytics', {
    method: 'post',
    body: '/post?postId=5&USER_CONTROLLED_INPUT'
}).finally(_ => window.location = '/')
```

The application incorporates the current request URL into the JavaScript URL without safely separating untrusted data from executable code.

This creates an opportunity to escape the existing string and modify the JavaScript expression.

The application also blocks certain characters, including ordinary space characters, making conventional payload construction difficult.

The vulnerability follows this general flow:

```text
User-Controlled URL Parameter
            |
            v
   Server-Side Processing
            |
            v
 JavaScript URL Construction
            |
            v
 Reflected Back to Blog Link
            |
            v
 JavaScript Context Breakout
            |
            v
 Character Filter Bypass
            |
            v
   JavaScript Execution
```

## Exploitation Steps

### 1. Identify the reflection point

Opened the PortSwigger Web Security Academy lab and navigated to one of the blog posts.

Observed that the URL contained a `postId` parameter identifying the selected post.

Inspected the Back to Blog link at the bottom of the page.

Identified that the link used a `javascript:` URL instead of a conventional HTTP navigation destination.

### 2. Inspect the JavaScript URL

Examined the Back to Blog link and analyzed the JavaScript code associated with its `href` attribute.

Identified that the link executed a `fetch()` request to the application's analytics endpoint.

The current page URL was included in the request body.

This established that additional query parameters could influence the JavaScript URL constructed by the application.

### 3. Analyze the character restrictions

Experimented with different inputs to understand how the application restricted potentially dangerous characters.

Identified that ordinary spaces were blocked, making conventional JavaScript syntax difficult to use.

The challenge also required the alert message to contain the string `1337`.

A conventional payload such as `alert(1337)` was therefore not suitable under the application's restrictions.

This required using alternative JavaScript language features to trigger the function.

### 4. Understand the bypass technique

The payload uses several JavaScript features together:

**Arrow functions**

An arrow function allows a block body to be created, making it possible to use the `throw` statement inside an expression assigned to a variable.

**Exception handling**

The JavaScript `throw` statement raises an exception.

By assigning the `alert` function to the global `onerror` handler, the exception can trigger the alert function.

**Comment-based separator**

The block comment `/**/` is used in place of an ordinary space to separate JavaScript tokens.

**Implicit string conversion**

Assigning the arrow function to the `toString` property of `window` and then forcing the window object to be converted into a string triggers the function.

Together, these techniques allow JavaScript execution without relying on a conventional function call containing parentheses.

### 5. Construct the XSS payload

Used the following payload in the vulnerable URL parameter:

```javascript
'},x=x=>{throw/**/onerror=alert,1337},toString=x,window+'',{x:'
```

The payload can be understood in the following sections.

**Part 1: Escape the existing context**

```javascript
'}
```

Closes the existing JavaScript string and surrounding object context.

**Part 2: Create an arrow function**

```javascript
x=x=>{
    throw/**/onerror=alert,1337
}
```

Creates an arrow function containing a `throw` statement.

The `onerror` handler is assigned to `alert`, and the thrown value is `1337`.

The comment replaces the ordinary whitespace separator.

**Part 3: Override string conversion**

```javascript
toString=x
```

Assigns the newly created function to the `toString` property of the window object.

**Part 4: Trigger the function**

```javascript
window+''
```

Forces implicit string conversion of the window object.

This invokes the overridden `toString` function, which executes the arrow function and raises the exception.

The browser invokes the registered error handler, causing the `alert` function to receive the error information containing `1337`.

**Part 5: Restore the surrounding syntax**

```javascript
,{x:'
```

Completes the injected expression in a way that maintains compatibility with the surrounding JavaScript structure.

### 6. Execute the exploit

Used the modified URL with the payload inserted into the `postId` query string.

The resulting URL structure was:

```text
https://YOUR-LAB-ID.web-security-academy.net/post?postId=5&%27},x=x=%3E{throw/**/onerror=alert,1337},toString=x,window%2b%27%27,{x:%27
```

Replaced `YOUR-LAB-ID` with the actual lab hostname.

Loaded the modified URL in the browser.

The application reflected the supplied input inside the JavaScript URL associated with the Back to Blog link.

Clicked the Back to Blog link at the bottom of the page to execute the generated JavaScript URL.

The injected JavaScript triggered the exception handler, which invoked `alert()` with an error message containing `1337`.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was the unsafe incorporation of user-controlled URL parameters into an executable JavaScript URL.

The application constructed the Back to Blog link using JavaScript code that included untrusted data in its executable context.

Character filtering was used as a defensive measure, but it did not prevent attackers from constructing alternative JavaScript expressions using language features such as arrow functions, exception handling, and implicit type conversion.

The application failed to separate untrusted data from executable JavaScript and relied on incomplete character restrictions.

## Impact

An attacker exploiting this type of reflected XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate application content and browser-side functionality.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Manipulate navigation behavior through attacker-controlled JavaScript URLs.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid constructing executable JavaScript URLs using untrusted input.
- Replace `javascript:` navigation links with normal navigation mechanisms.
- Separate application data from executable JavaScript.
- Apply context-aware output encoding.
- Treat all user-controlled URL parameters as untrusted.
- Validate and allowlist accepted URL parameters.
- Avoid relying exclusively on character blacklists to prevent XSS.
- Implement a restrictive Content Security Policy (CSP) as an additional defense.
- Review dynamically generated navigation links for unsafe JavaScript execution contexts.

## Tools Used

- Burp Suite Community Edition
- Browser Developer Tools
- Browser Inspector
- PortSwigger Web Security Academy

## Skills Practiced

- Reflected XSS identification
- JavaScript URL analysis
- URL parameter manipulation
- JavaScript context analysis
- Character-filter bypass techniques
- Arrow function construction
- JavaScript exception handling
- `onerror` event handler analysis
- Implicit type conversion
- JavaScript `toString()` manipulation
- Advanced XSS payload construction
- Browser-side JavaScript execution

## Key Takeaways

- JavaScript URLs represent executable contexts and must not incorporate untrusted input.
- Character filtering alone is not a reliable defense against XSS.
- JavaScript language features can be combined to construct expressions that bypass simplistic character restrictions.
- Arrow functions allow statement blocks to be used within expressions.
- The `throw` statement can be combined with the global `onerror` handler to invoke JavaScript functions through exception handling.
- The `toString()` method can be overridden to execute code during implicit object-to-string conversion.
- Block comments can sometimes replace whitespace separators when constructing JavaScript expressions.
- Separating untrusted data from executable JavaScript is essential for preventing XSS.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — Reflected XSS in a JavaScript URL with some characters blocked
