# Stored Cross-Site Scripting (XSS) into onclick Event with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes and Backslash Escaped

## Objective

Exploit a stored Cross-Site Scripting vulnerability in the blog comment functionality by bypassing HTML encoding and JavaScript escaping protections in an `onclick` event-handler attribute.

The objective was to inject JavaScript through the comment's Website field and execute the `alert()` function when another user clicks the comment author's name.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a stored XSS vulnerability in the application's blog comment functionality.

The application allows users to submit comments containing information such as their name, email address, website URL, and comment content.

The submitted comment information is stored by the application and displayed when the corresponding blog post is accessed.

The application reflects the supplied Website value inside an HTML `onclick` event-handler attribute associated with the comment author's name.

Although the application applies several security measures, including HTML encoding of angle brackets and double quotes and escaping of single quotes and backslashes, these protections can be bypassed using HTML character references.

By supplying the `&apos;` HTML entity within the Website field, it is possible to introduce single quotes into the JavaScript event-handler context after the browser processes the HTML response.

This allows an attacker to inject a JavaScript expression that executes when the comment author's name is clicked.

## Vulnerability

The vulnerability exists in the unsafe handling of user-controlled Website input when it is stored and subsequently rendered inside an HTML event-handler attribute.

The application uses an `onclick` event handler that contains user-controlled data.

The application attempts to protect this context by:

- HTML-encoding angle brackets.
- HTML-encoding double quotes.
- Escaping single quotes.
- Escaping backslashes.

However, the application does not correctly account for HTML character references.

The `&apos;` HTML entity represents a single quotation mark.

When the browser parses the HTML response, it decodes HTML character references inside attribute values before processing the JavaScript event-handler code.

Consequently, the encoded apostrophe can become a JavaScript string delimiter, allowing an attacker to break out of the existing string context.

The vulnerability follows this general flow:

```text
User-Controlled Website Input
             |
             v
       Comment Submission
             |
             v
       Server-Side Storage
             |
             v
      HTML Response Generation
             |
             v
   onclick Event-Handler Attribute
             |
             v
     HTML Entity Decoding
             |
             v
   JavaScript String Context Breakout
             |
             v
       JavaScript Execution
```

Because the malicious value is stored, it can affect other visitors who view the comment and interact with the author's name.

## Exploitation Steps

### 1. Identify the comment functionality

Opened the PortSwigger Web Security Academy lab and navigated to a blog post containing the comment functionality.

Identified the available comment form, which included the following fields:

- Name
- Email
- Website
- Comment

Submitted a comment containing a random alphanumeric string in the Website field.

Enabled Intercept in Burp Suite Proxy and captured the comment submission request.

Forwarded the request and sent it to Burp Repeater for further analysis.

### 2. Inspect the stored comment response

Made a second request in the browser to view the blog post containing the submitted comment.

Intercepted this request using Burp Suite and sent it to another Burp Repeater tab.

Inspected the HTTP response and located the submitted Website value.

Observed that the supplied value was reflected inside an `onclick` event-handler attribute associated with the comment author's name.

This identified the JavaScript event-handler attribute as the vulnerable injection context.

### 3. Analyze the existing security protections

Examined how the application processed special characters in the submitted Website value.

Identified the following protections:

- Angle brackets were HTML-encoded.
- Double quotes were HTML-encoded.
- Single quotes were escaped.
- Backslashes were escaped.

These protections prevented straightforward injection using ordinary quotation marks and HTML markup.

However, the application did not correctly handle HTML character references within the event-handler attribute.

This created an opportunity to bypass the existing escaping mechanism using an encoded apostrophe.

### 4. Construct the XSS payload

Modified the Website field and submitted the following payload:

```text
http://foo?&apos;-alert(1)-&apos;
```

The payload uses the `&apos;` HTML entity to represent single quotation marks.

When the browser parses the HTML response, the entity is decoded into an actual apostrophe before the JavaScript event-handler code is processed.

This allows the injected expression to break out of the original JavaScript string context.

The expression:

```javascript
'-alert(1)-'
```

introduces the `alert(1)` function into the event-handler code.

### 5. Verify JavaScript execution

Submitted the modified comment through the Website field.

Loaded the blog post containing the stored comment and inspected the resulting response.

Right-clicked the page and selected Copy URL.

Opened the copied URL in the browser.

Clicked the name displayed above the submitted comment.

The browser processed the modified `onclick` event handler and executed the injected JavaScript.

The `alert(1)` function was successfully triggered, demonstrating the stored XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was insufficient context-aware output encoding when rendering user-controlled data inside an HTML event-handler attribute.

The application attempted to escape potentially dangerous characters but failed to account for how the browser processes HTML character references.

The browser decodes HTML entities in attribute values before interpreting the JavaScript contained within event-handler attributes.

This allowed the `&apos;` entity to become an actual single quotation mark and bypass the application's intended JavaScript string escaping.

The combination of stored user-controlled input, inline JavaScript event handlers, and incorrect handling of HTML character references resulted in stored XSS.

## Impact

An attacker exploiting this type of stored XSS vulnerability may be able to:

- Execute arbitrary JavaScript when visitors interact with the affected comment.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through victims' authenticated sessions, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Affect multiple visitors who view and interact with the compromised comment.

Unlike reflected XSS, the malicious input is stored by the application and can affect visitors accessing the affected blog post later.

The demonstrated payload requires the victim to click the comment author's name.

## Mitigation

- Avoid inserting untrusted user input directly into inline JavaScript event-handler attributes.
- Prefer JavaScript event listeners such as `addEventListener()` instead of inline event handlers.
- Apply context-aware output encoding for both HTML attributes and JavaScript contexts.
- Properly handle HTML character references during output encoding.
- Treat all user-submitted comment fields, including Website values, as untrusted.
- Validate Website URLs against permitted schemes and formats.
- Use safe DOM manipulation methods instead of dynamically constructing HTML attributes.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.
- Review stored user-generated content for unsafe HTML and JavaScript contexts.

## Tools Used

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Repeater
- Browser Developer Tools
- PortSwigger Web Security Academy

## Skills Practiced

- Stored XSS identification
- HTTP request and response analysis
- HTML event-handler attribute analysis
- JavaScript string context analysis
- HTML character reference encoding
- Understanding `&apos;` entity decoding
- JavaScript escaping analysis
- Stored input manipulation
- XSS filter bypass techniques
- Browser event handling
- Burp Suite request manipulation

## Key Takeaways

- Stored XSS can occur when user-submitted data is stored and later rendered inside executable JavaScript contexts.
- HTML event-handler attributes such as `onclick` can introduce XSS vulnerabilities when they contain untrusted input.
- Escaping single quotes does not guarantee security when HTML character references are not handled correctly.
- The browser decodes HTML entities in attribute values before processing their JavaScript event-handler code.
- The `&apos;` entity can represent a single quotation mark and bypass certain filtering mechanisms in mixed HTML and JavaScript contexts.
- Understanding browser parsing order is essential when analyzing complex XSS vulnerabilities.
- Avoiding inline event handlers and applying context-aware output encoding are important defensive practices.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped
