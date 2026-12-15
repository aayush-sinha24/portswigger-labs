# Reflected DOM-Based Cross-Site Scripting (XSS)

## Objective

Exploit a reflected DOM-based XSS vulnerability in which user-controlled input is reflected in a JSON response and subsequently processed using JavaScript's unsafe `eval()` function.

The objective was to execute JavaScript in the browser and trigger the `alert()` function.

## Lab Overview

The application contains a search functionality that sends user-controlled input to the server.

The server reflects the submitted search term inside a JSON response named `search-results`.

A client-side JavaScript file processes this response using `eval()`. Since the response contains user-controlled data, improper handling of special characters allows the input to escape its intended string context and execute JavaScript.

## Vulnerability

The vulnerable client-side JavaScript file was:

```text
/resources/js/searchResults.js
```

The response was processed using the following JavaScript statement:

```javascript
eval('var searchResultsObj = ' + this.responseText);
```

The application escaped quotation marks in the reflected search term but failed to escape backslashes correctly.

This created an opportunity to manipulate how JavaScript interpreted the response.

Because the response was evaluated as executable JavaScript instead of being safely parsed as JSON, an attacker could inject an executable expression.

## Exploitation Steps

### 1. Identify the reflection point

Enabled Intercept in Burp Suite Proxy.

Submitted a random test string through the application's search functionality and intercepted the resulting request.

After forwarding the request, observed that the submitted search term was reflected inside a JSON response named `search-results`.

### 2. Inspect the client-side JavaScript

Opened the application's Site Map in Burp Suite and located the `searchResults.js` file.

Inspected the JavaScript code and identified the use of `eval()` to process the server response.

This established that the reflected input was eventually interpreted as JavaScript.

### 3. Analyze special-character handling

Experimented with different search inputs to understand how the application handled special characters.

Observed that quotation marks were escaped, but backslashes were not properly escaped.

This meant that a specially crafted backslash could interfere with the application's existing quotation-mark escaping.

### 4. Construct the XSS payload

Submitted the following payload through the search functionality:

```text
\"-alert(1)}//
```

The payload exploited the incorrect handling of backslashes.

When the server attempted to escape the quotation mark, the additional backslash effectively cancelled the intended escaping.

The resulting JavaScript interpretation allowed the string to be terminated, the `alert(1)` expression to execute, and the remaining object content to be commented out.

### 5. Verify JavaScript execution

The modified response was processed by the vulnerable `eval()` statement.

The injected JavaScript executed in the browser and triggered the `alert(1)` function.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was the unsafe use of JavaScript's `eval()` function to process a server response containing user-controlled input.

The application also failed to escape backslashes correctly while handling reflected data.

Instead of treating the response strictly as data, the application interpreted it as executable JavaScript.

## Impact

An attacker exploiting a reflected DOM XSS vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and page content.
- Perform unauthorized actions using the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.

The actual impact depends on the application's functionality, session protections, and the information accessible in the victim's browser.

## Mitigation

- Avoid using `eval()` to process server responses.
- Use `JSON.parse()` to safely parse JSON data.
- Properly escape backslashes and other special characters.
- Apply context-aware output encoding.
- Treat all user-controlled input as untrusted.
- Implement a restrictive Content Security Policy (CSP) as an additional security layer.
- Review client-side JavaScript for unsafe sources and sinks.

## Tools Used

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Site Map
- Firefox
- PortSwigger Web Security Academy

## Skills Practiced

- Reflected DOM-based XSS identification
- HTTP request and response analysis
- Client-side JavaScript analysis
- Identifying unsafe JavaScript sinks
- Understanding `eval()` misuse
- Input escaping and JavaScript context analysis
- XSS payload construction
- Burp Suite traffic inspection

## Key Takeaways

- Reflected DOM XSS occurs when server-reflected input is subsequently processed unsafely by client-side JavaScript.
- A JSON response is not automatically safe when application code evaluates it as executable JavaScript.
- Incorrect backslash escaping can undermine quotation-mark escaping.
- Identifying the flow from user-controlled input to a dangerous JavaScript sink is essential when testing DOM-based vulnerabilities.
- `JSON.parse()` should be used instead of `eval()` when processing JSON responses.

---

**Status:** ✅ Solved
