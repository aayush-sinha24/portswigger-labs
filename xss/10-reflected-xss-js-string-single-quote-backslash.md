# Reflected Cross-Site Scripting (XSS) in JavaScript String with Single Quote and Backslash Escaped

## Objective

Exploit a reflected Cross-Site Scripting vulnerability in which user-controlled search input is reflected inside a JavaScript string, with single quotes and backslashes escaped by the application.

The objective was to bypass the existing JavaScript string protections by terminating the surrounding script element, injecting a new script element, and executing JavaScript using the `alert()` function.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a reflected XSS vulnerability in the application's search query tracking functionality.

The application accepts user-controlled input through its search functionality and reflects the submitted search term inside a JavaScript string within the HTTP response.

The application attempts to prevent JavaScript string breakout by escaping single quotes and backslashes.

Although these protections make ordinary JavaScript string termination difficult, the application does not HTML-encode angle brackets.

This creates an alternative exploitation technique.

An attacker can inject a closing `</script>` tag followed by a new script element containing malicious JavaScript.

The browser processes the HTML structure before interpreting the JavaScript inside the script elements. Consequently, the injected closing script tag can terminate the original script block even when the supplied input is located inside a JavaScript string.

## Vulnerability

The vulnerability exists because user-controlled search input is reflected inside a JavaScript string within an HTML script element without safely preventing HTML script-element termination.

The application attempts to protect the JavaScript string by escaping:

- Single quotation marks (`'`)
- Backslashes (`\`)

However, angle brackets remain available for injection.

The vulnerable context can be represented conceptually as:

```html
<script>
    var searchTerm = 'USER_CONTROLLED_INPUT';
</script>
```

The application reflects the supplied search value inside this existing script block.

Since the HTML parser recognizes a closing `</script>` tag while parsing the HTML document, an attacker can terminate the original script element and introduce another script element.

The vulnerability follows this general flow:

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
  Injected </script> Element
          |
          v
 Original Script Terminated
          |
          v
 New Script Element Introduced
          |
          v
    JavaScript Execution
```

This demonstrates that escaping characters within a JavaScript string is not sufficient when the surrounding HTML script-element context remains vulnerable.

## Exploitation Steps

### 1. Identify the reflection point

Opened the PortSwigger Web Security Academy lab and located the blog search functionality.

Submitted a random alphanumeric string through the search box to identify how the application handled the supplied input.

Enabled Intercept in Burp Suite Proxy and captured the resulting search request.

Forwarded the request and sent it to Burp Repeater for further analysis.

### 2. Inspect the reflected response

Examined the HTTP response in Burp Suite Repeater.

Observed that the submitted search term was reflected inside a JavaScript string within a script element.

This established that the injection context was JavaScript rather than a normal HTML text or attribute context.

### 3. Analyze the escaping mechanism

Experimented with different search inputs to understand how the application handled special characters.

Submitted the following test input:

```text
test'payload
```

Observed that the single quotation mark was escaped with a backslash.

This prevented the straightforward termination of the existing JavaScript string.

The application also escaped backslashes, making conventional JavaScript string manipulation unsuitable for the intended bypass.

However, further analysis revealed that angle brackets were not HTML-encoded.

This provided an alternative method of escaping the vulnerable context by terminating the surrounding HTML script element.

### 4. Construct the XSS payload

Replaced the original search input with the following payload:

```html
</script><script>alert(1)</script>
```

The payload contains three important components:

**First component:**

```html
</script>
```

Terminates the original HTML script element.

**Second component:**

```html
<script>alert(1)</script>
```

Introduces a new script element containing the JavaScript expression.

The browser's HTML parser recognizes the closing script tag before the JavaScript parser processes the contents of the original script.

As a result, the injected script element can execute independently of the original JavaScript string context.

### 5. Verify JavaScript execution

Submitted the crafted payload through the search functionality using Burp Suite.

After obtaining the modified response, right-clicked the search result and selected Copy URL.

Pasted the copied URL into the browser and loaded the page.

The injected script element was interpreted by the browser and executed the `alert(1)` function.

The successful JavaScript execution demonstrated the reflected XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was insufficient protection of the HTML script-element context when reflecting user-controlled input.

The application escaped single quotes and backslashes inside the JavaScript string but failed to prevent the injection of HTML script-closing markup.

Because HTML parsing occurs before the JavaScript parser processes the contents of script elements, an attacker could terminate the original script block and introduce a separate executable script element.

The application focused on JavaScript string escaping without adequately protecting the surrounding HTML context.

## Impact

An attacker exploiting this type of reflected XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Manipulate browser-side application functionality.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid embedding untrusted input directly inside executable JavaScript code.
- Apply context-aware output encoding for both JavaScript and HTML contexts.
- Prevent untrusted input from introducing HTML script-closing elements.
- Separate application data from executable JavaScript.
- Use safe data serialization mechanisms instead of dynamically constructing JavaScript code.
- Treat all user-controlled search parameters as untrusted.
- Implement a restrictive Content Security Policy (CSP) as an additional security layer.
- Review reflected input locations for unsafe script-element handling.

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
- HTML script-element parsing
- Script tag breakout techniques
- Understanding single-quote escaping
- Understanding backslash escaping
- HTML and JavaScript parser interaction
- XSS payload construction
- Browser-side JavaScript execution
- Burp Suite request manipulation

## Key Takeaways

- Reflected XSS can occur even when an application escapes single quotes and backslashes inside JavaScript strings.
- JavaScript string escaping and HTML script-element protection are separate security concerns.
- The browser's HTML parser recognizes closing script tags before the JavaScript code inside them is interpreted.
- Injecting a closing script tag can allow an attacker to terminate an existing script element and introduce a new one.
- Understanding the interaction between HTML parsing and JavaScript parsing is essential when analyzing complex XSS vulnerabilities.
- Context-aware output encoding and separating untrusted data from executable code are essential defensive practices.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — Reflected XSS into a JavaScript string with single quote and backslash escaped
