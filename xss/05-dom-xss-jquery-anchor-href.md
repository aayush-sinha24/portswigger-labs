# DOM-Based Cross-Site Scripting (XSS) in jQuery Anchor href Attribute

## Objective

Exploit a DOM-based Cross-Site Scripting vulnerability caused by the unsafe assignment of user-controlled URL parameters to an anchor element's `href` attribute using jQuery.

The objective was to manipulate the application's Back link by injecting a JavaScript URL and execute JavaScript in the browser using `alert(document.cookie)`.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a DOM-based XSS vulnerability in the application's Submit Feedback functionality.

The application contains a Back link that allows users to navigate to a previously specified location.

The destination of this link is controlled through a URL query parameter named `returnPath`.

Client-side JavaScript retrieves this parameter using `window.location.search` and assigns its value to the Back link's `href` attribute through jQuery's `.attr()` function.

Since the application does not validate the supplied URL scheme, an attacker can provide a JavaScript URL instead of a normal navigation destination.

When the victim clicks the Back link, the browser executes the supplied JavaScript.

## Vulnerability

The vulnerability exists in the way the application handles user-controlled URL parameters when dynamically assigning anchor attributes.

The vulnerable JavaScript logic can be represented as:

```javascript
$(function() {
    $('#backLink').attr(
        "href",
        (new URLSearchParams(window.location.search))
        .get('returnPath')
    );
});
```

The application uses the following source and sink:

**Source:**

```javascript
window.location.search
```

**Sink:**

```javascript
$('#backLink').attr("href", ...)
```

The `returnPath` parameter is extracted from the URL and assigned directly to the `href` attribute of the Back link.

Because the application does not restrict the URL schemes that can be assigned, an attacker can supply a `javascript:` URL.

The browser interprets this as executable JavaScript when the affected link is activated.

## Exploitation Steps

### 1. Identify the Submit Feedback functionality

Opened the PortSwigger Web Security Academy lab.

Navigated to the Submit Feedback page using the application's feedback link.

Observed that the page contained a Back link at the bottom.

The URL contained a parameter named `returnPath`, which initially held the normal navigation destination.

### 2. Inspect the Back link

Opened Browser Developer Tools and inspected the Back link.

Identified the anchor element and observed that its `href` attribute contained the value supplied through the `returnPath` parameter.

The relevant element was:

```html
<a id="backLink" href="/">Back</a>
```

This established that the URL parameter controlled the destination of the anchor element.

### 3. Analyze the client-side JavaScript

Inspected the JavaScript responsible for configuring the Back link.

Identified that the application used jQuery's `.attr()` function to assign the `returnPath` parameter to the anchor's `href` attribute.

The application accepted the supplied value without validating whether it represented a safe navigation destination.

This created an opportunity to supply a JavaScript URL instead of a conventional HTTP or HTTPS URL.

### 4. Construct the XSS payload

Modified the `returnPath` parameter using the following payload:

```text
javascript:alert(document.cookie)
```

The resulting URL followed this structure:

```text
/feedback?returnPath=javascript:alert(document.cookie)
```

The payload uses the `javascript:` URL scheme to instruct the browser to execute JavaScript when the Back link is clicked.

The `alert(document.cookie)` expression was used to demonstrate successful JavaScript execution and access to cookies exposed through the browser's document interface.

### 5. Trigger JavaScript execution

Loaded the modified URL in the browser.

Inspected the Back link again and observed that its `href` attribute now contained the supplied JavaScript URL.

Clicked the Back link.

The browser executed the JavaScript associated with the link and displayed the `alert()` dialog containing the accessible cookie information.

The successful execution demonstrated the DOM-based XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was insufficient validation of user-controlled URL parameters before assigning them to an anchor element's `href` attribute.

The application retrieved the `returnPath` parameter from `window.location.search` and passed it directly to jQuery's `.attr()` function.

Although jQuery safely assigns the attribute value without requiring HTML-string injection, this does not guarantee that the assigned URL scheme is safe.

The application failed to reject dangerous URL schemes such as `javascript:`.

## Impact

An attacker exploiting this type of DOM-based XSS vulnerability may be able to:

- Execute arbitrary JavaScript when a victim activates the manipulated link.
- Access information exposed to JavaScript within the application's origin.
- Manipulate application content and browser-side functionality.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Display malicious content or conduct phishing attacks.
- Redirect users through attacker-controlled destinations.

The actual impact depends on the application's functionality, browser protections, session configuration, and the information accessible to client-side JavaScript.

## Mitigation

- Validate all user-controlled URL parameters before assigning them to anchor attributes.
- Allow only explicitly permitted URL schemes, such as approved HTTP and HTTPS destinations.
- Prefer allowing relative application paths when external navigation is unnecessary.
- Reject dangerous schemes such as `javascript:`.
- Use the JavaScript `URL` API to parse and validate navigation destinations.
- Apply strict allowlisting for permitted hosts and navigation destinations.
- Treat all URL parameters as untrusted input.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.

## Tools Used

- Browser Developer Tools
- Browser Inspector
- PortSwigger Web Security Academy

## Skills Practiced

- DOM-based XSS identification
- Source-to-sink analysis
- Understanding `window.location.search`
- jQuery DOM manipulation
- jQuery `.attr()` analysis
- HTML anchor attribute manipulation
- JavaScript URL scheme identification
- URL parameter manipulation
- Browser navigation behavior analysis
- XSS payload construction

## Key Takeaways

- DOM-based XSS can occur when client-side JavaScript uses untrusted URL parameters in security-sensitive DOM operations.
- jQuery's `.attr()` function can introduce security risks when attacker-controlled URL values are assigned to navigation attributes.
- An anchor's `href` attribute can accept JavaScript URLs, which execute when the link is activated.
- Attribute assignment and URL scheme validation are two different security concerns.
- User-controlled navigation destinations should always be validated against an explicit allowlist.
- Preventing XSS requires understanding how browser APIs interpret assigned values, not just how input is inserted into HTML.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — DOM XSS in jQuery anchor href attribute sink using location.search source
