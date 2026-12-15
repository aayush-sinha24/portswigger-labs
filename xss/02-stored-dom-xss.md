# Stored DOM-Based Cross-Site Scripting (XSS)

## Objective

Exploit a stored DOM-based XSS vulnerability in the blog comment functionality by bypassing an ineffective client-side input sanitization mechanism.

The objective was to inject HTML through a blog comment and execute JavaScript in the browser using the `alert()` function.

## Lab Overview

The application provides a blog comment functionality that allows users to submit comments.

The submitted comment is stored by the application and processed when the blog post is viewed later.

The application attempts to prevent XSS by encoding angle brackets using JavaScript's `replace()` function.

However, the sanitization mechanism only replaces the first occurrence when the search argument is a string. By placing an additional pair of angle brackets at the beginning of the comment, it is possible to bypass this filtering and inject HTML that executes JavaScript.

## Vulnerability

The vulnerability exists in the way the application processes stored user-submitted comments.

The application uses JavaScript's `replace()` function to encode angle brackets in an attempt to prevent HTML injection.

However, when `replace()` receives a string as its first argument, it replaces only the first occurrence of the matched value.

This creates an incomplete sanitization mechanism.

An attacker can exploit this behavior by including an extra pair of angle brackets at the beginning of the comment.

The initial angle brackets are encoded by the application, but subsequent angle brackets remain unaffected.

As a result, the injected HTML is interpreted by the browser when the stored comment is rendered.

## Exploitation Steps

### 1. Identify the comment functionality

Opened the blog post and inspected the available comment functionality.

Identified that users could submit comments which were stored by the application and displayed when the blog post was accessed.

### 2. Analyze the input filtering

Submitted test input containing HTML special characters and observed how the application processed the comment.

Identified that the application attempted to encode angle brackets using JavaScript's `replace()` function.

Further analysis revealed that the filtering mechanism did not replace every occurrence of the characters.

### 3. Identify the sanitization weakness

The important behavior was that JavaScript's `replace()` function, when given a string as its first argument, replaces only the first matching occurrence.

Therefore, including an additional pair of angle brackets at the beginning of the comment allowed the initial characters to be encoded while leaving the subsequent HTML markup unaffected.

### 4. Construct the XSS payload

Submitted the following payload as a blog comment:

```html
<><img src=1 onerror=alert(1)>
```

The initial angle brackets were processed by the application's incomplete filtering mechanism.

The remaining `img` element was not properly neutralized and was interpreted as HTML by the browser.

### 5. Trigger JavaScript execution

When the stored comment was rendered, the browser attempted to load the image specified by the invalid `src` value.

The image-loading failure triggered the `onerror` event handler.

The event handler executed `alert(1)`, demonstrating successful JavaScript execution.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was incomplete input sanitization.

The application relied on JavaScript's `replace()` function with a string argument to encode angle brackets.

Since only the first occurrence was replaced, additional angle brackets could remain unencoded.

The application also failed to ensure that stored user-generated content was safely handled before being interpreted as HTML by the browser.

## Impact

An attacker exploiting a stored DOM XSS vulnerability may be able to:

- Execute arbitrary JavaScript in the browsers of users viewing the affected blog post.
- Inject malicious HTML into stored comments.
- Manipulate page content and application behavior.
- Perform unauthorized actions through a victim's authenticated session, depending on application protections.
- Display phishing content or redirect users to malicious websites.
- Affect multiple users who access the compromised content.

Unlike reflected XSS, the malicious input is stored by the application and can affect users who access the affected content later.

## Mitigation

- Avoid relying on simple string replacement for HTML sanitization.
- Use a well-maintained HTML sanitization library when user-submitted HTML must be allowed.
- Encode untrusted data appropriately for its output context.
- Prefer safe DOM APIs such as `textContent` when displaying plain text.
- Avoid inserting untrusted input directly into HTML using unsafe DOM sinks.
- Validate and sanitize user-generated content on the server side where appropriate.
- Treat stored comments and other user-generated content as untrusted data.

## Tools Used

- Burp Suite Community Edition
- Firefox
- Browser Developer Tools
- PortSwigger Web Security Academy

## Skills Practiced

- Stored DOM-based XSS identification
- Blog comment functionality testing
- Input sanitization analysis
- JavaScript `replace()` behavior
- HTML injection
- Event-handler-based JavaScript execution
- Stored input processing analysis
- XSS filter bypass techniques

## Key Takeaways

- Stored DOM XSS occurs when user-controlled data is stored and later processed unsafely by client-side JavaScript.
- JavaScript's `replace()` function replaces only the first occurrence when its search argument is a string.
- Incomplete sanitization can leave additional HTML markup unaffected.
- User-generated content must be treated as untrusted even after it has been stored.
- Context-aware output encoding and safe DOM APIs are essential for preventing DOM-based XSS.
- Simple character replacement is not a reliable substitute for proper HTML sanitization.

---

**Status:** ✅ Solved
