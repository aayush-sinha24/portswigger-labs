# Reflected Cross-Site Scripting (XSS) into HTML Context with Most Tags and Attributes Blocked

## Objective

Exploit a reflected Cross-Site Scripting vulnerability in the application's search functionality by bypassing a Web Application Firewall (WAF) that blocks most commonly used HTML tags and event-handler attributes.

The objective was to identify permitted HTML elements and event handlers, construct an XSS payload using the allowed elements, and execute the browser's `print()` function without requiring direct user interaction.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a reflected XSS vulnerability protected by a Web Application Firewall (WAF).

The application reflects user-controlled search input into the HTML response.

However, the WAF applies filtering rules that block commonly used XSS payloads, including standard HTML elements and event-handler attributes.

A conventional payload such as:

```html
<img src=1 onerror=print()>
```

is blocked by the application.

Instead of relying on commonly used HTML elements, the vulnerability can be exploited by identifying which tags and attributes are still permitted by the filtering mechanism.

Using Burp Suite Intruder, it is possible to enumerate available HTML tags and event handlers and identify a combination that bypasses the WAF.

The lab's successful exploitation uses the `<body>` element with an `onresize` event handler.

An iframe is then used to trigger the resize event automatically, allowing the `print()` function to execute without requiring the victim to interact with the page.

## Vulnerability

The vulnerability exists because the application reflects user-controlled search input into an HTML context without sufficiently restricting all executable HTML constructs.

The WAF attempts to prevent XSS by blocking commonly used HTML tags and event-handler attributes.

However, the filtering mechanism does not block every possible HTML element and event handler.

Testing revealed that:

- The `<body>` HTML element was permitted.
- The `onresize` event handler was permitted.
- Common elements such as `<img>` and their associated event handlers were blocked.

This allowed an attacker to construct an alternative HTML injection payload.

The vulnerability follows this general flow:

```text
User-Controlled Search Input
            |
            v
      WAF Filtering
            |
            v
  Identify Permitted HTML Tags
            |
            v
 Identify Permitted Event Handlers
            |
            v
     Inject HTML Element
            |
            v
      Trigger onresize
            |
            v
       JavaScript Execution
```

## Exploitation Steps

### 1. Identify the reflected input

Opened the PortSwigger Web Security Academy lab and located the search functionality.

Submitted a random alphanumeric search string to identify how the application processed user-controlled input.

Intercepted the resulting request using Burp Suite Proxy.

Forwarded the request and examined the corresponding HTTP response.

Identified that the supplied search term was reflected inside the application's HTML response.

### 2. Test the existing WAF protection

Attempted a conventional XSS payload:

```html
<img src=1 onerror=print()>
```

Observed that the application blocked the request.

This indicated that the WAF was filtering commonly used HTML elements and event-handler combinations.

Rather than repeatedly modifying the same payload, the next step was to identify which HTML elements and attributes were permitted.

### 3. Enumerate permitted HTML tags using Burp Intruder

Opened Burp Suite and selected the captured search request.

Sent the request to Burp Intruder.

In the Positions tab, replaced the search parameter value with:

```text
<>
```

Placed the payload positions between the angle brackets:

```text
<§§>
```

Opened the PortSwigger XSS Cheat Sheet and selected **Copy tags to clipboard**.

Returned to Burp Intruder and pasted the copied HTML tag list into the Payloads configuration.

Started the attack.

After the attack completed, examined the HTTP response status codes.

Observed that most HTML tag payloads produced HTTP `400` responses.

However, the `body` tag produced an HTTP `200` response.

This indicated that the `<body>` element was permitted by the WAF.

### 4. Enumerate permitted event-handler attributes

After identifying the permitted `body` element, tested which event-handler attributes were accepted.

Replaced the search parameter with:

```text
<body%20=1>
```

Placed the payload position immediately before the equals sign:

```text
<body%20§§=1>
```

Opened the PortSwigger XSS Cheat Sheet and selected **Copy events to clipboard**.

Returned to Burp Intruder, cleared the previous payload list, and pasted the event-handler names into the Payloads configuration.

Started the attack.

Examined the resulting HTTP status codes.

Observed that most event-handler payloads produced HTTP `400` responses.

However, the `onresize` attribute produced an HTTP `200` response.

This identified the permitted combination:

```html
<body onresize=print()>
```

### 5. Construct the XSS payload

The identified HTML element and event handler were combined into the following payload:

```html
"><body onresize=print()>
```

The payload performs two important operations.

**HTML context breakout**

```html
">
```

Terminates the existing quoted search input attribute and closes the surrounding HTML element.

**Event-handler injection**

```html
<body onresize=print()>
```

Introduces a body element containing an `onresize` event handler.

When the embedded page's viewport is resized, the event handler executes the browser's `print()` function.

However, the event must be triggered automatically to satisfy the lab objective.

### 6. Construct the iframe-based exploit

Opened the PortSwigger Exploit Server.

Inserted the following payload into the Body section:

```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/?search=%22%3E%3Cbody%20onresize=print()%3E" onload=this.style.width='100px'>
```

Replaced `YOUR-LAB-ID` with the actual lab hostname.

The iframe loads the vulnerable application with the crafted search parameter.

The important part of the iframe payload is:

```html
onload=this.style.width='100px'
```

This changes the iframe's width after it loads.

Changing the iframe's viewport dimensions triggers a resize event in the embedded page.

The injected `<body onresize=print()>` event handler then executes the `print()` function.

### 7. Deliver the exploit to the victim

Saved the iframe payload using the **Store** option on the Exploit Server.

Selected **Deliver exploit to victim**.

The victim's browser loaded the iframe, and the iframe's `onload` handler changed its width.

This triggered the `onresize` event in the embedded vulnerable application.

The injected event handler executed `print()` automatically without requiring direct victim interaction.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was incomplete XSS filtering by the application's Web Application Firewall.

The application relied on blocking commonly used HTML tags and event-handler attributes rather than ensuring that untrusted input could not introduce executable HTML.

Although common payloads were blocked, alternative HTML elements and event handlers remained available.

The reflected input was still interpreted in an HTML context, allowing the injected `<body>` element and its `onresize` event handler to execute.

The filtering mechanism therefore provided incomplete protection against reflected XSS.

## Impact

An attacker exploiting this type of reflected XSS vulnerability may be able to:

- Execute JavaScript in another user's browser.
- Manipulate application content and browser-side functionality.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Deliver browser-based attacks through attacker-controlled URLs.
- Bypass incomplete WAF filtering rules using alternative HTML elements and event handlers.

The actual impact depends on the application's functionality, session protections, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid reflecting untrusted input directly into executable HTML contexts.
- Apply context-aware output encoding before inserting user-controlled data into HTML.
- Use safe templating mechanisms with automatic output encoding.
- Prefer safe DOM APIs such as `textContent` when displaying plain text.
- Avoid relying exclusively on WAF rules or HTML tag blacklists to prevent XSS.
- Validate and sanitize user-controlled input where appropriate.
- Implement a restrictive Content Security Policy (CSP) as an additional layer of defense.
- Regularly review WAF filtering rules for bypass opportunities.
- Treat all user-controlled search parameters as untrusted.

## Tools Used

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Intruder
- PortSwigger XSS Cheat Sheet
- PortSwigger Exploit Server
- Browser Developer Tools
- PortSwigger Web Security Academy

## Skills Practiced

- Reflected XSS identification
- HTTP request and response analysis
- Web Application Firewall testing
- HTML tag enumeration
- Event-handler enumeration
- Burp Intruder payload configuration
- HTTP response status analysis
- XSS filter bypass techniques
- HTML context breakout
- Event-driven JavaScript execution
- Iframe-based exploit construction
- Automatic event triggering
- Exploit Server configuration and delivery

## Key Takeaways

- Blocking common HTML tags does not guarantee protection against XSS.
- Burp Intruder can be used to systematically enumerate permitted HTML tags and event-handler attributes.
- HTTP response status codes can help identify which payloads are accepted or blocked.
- The `<body>` element can provide an alternative injection context when common HTML elements are filtered.
- The `onresize` event handler can be used to trigger JavaScript execution when the embedded page's viewport changes.
- An iframe can be used to automatically trigger browser events without requiring direct victim interaction.
- WAF filtering should be treated as an additional defensive layer rather than a replacement for context-aware output encoding.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — Reflected XSS into HTML context with most tags and attributes blocked
