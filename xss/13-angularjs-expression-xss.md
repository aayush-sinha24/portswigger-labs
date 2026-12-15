# DOM-Based Cross-Site Scripting (XSS) in AngularJS Expression

## Objective

Exploit a DOM-based Cross-Site Scripting vulnerability caused by the unsafe processing of user-controlled search input inside an AngularJS expression.

The objective was to execute an AngularJS expression that invokes JavaScript's `alert()` function, demonstrating how client-side template expression injection can lead to arbitrary JavaScript execution.

## Lab Overview

This PortSwigger Web Security Academy lab demonstrates a DOM-based XSS vulnerability in the application's search functionality.

The application uses AngularJS, a JavaScript framework that processes HTML elements containing the `ng-app` directive.

AngularJS supports expressions enclosed within double curly braces:

```javascript
{{ expression }}
```

These expressions are evaluated by AngularJS when the application processes the relevant HTML content.

The application reflects user-controlled search input into an area processed by AngularJS.

Although the application HTML-encodes angle brackets and double quotes, this does not prevent AngularJS from interpreting specially crafted expressions enclosed within double curly braces.

An attacker can exploit this behavior by injecting an AngularJS expression that accesses JavaScript functionality through the expression's object properties.

## Vulnerability

The vulnerability exists because user-controlled input is incorporated into content processed by AngularJS as a template expression.

The application uses the following AngularJS directive:

```html
<div ng-app>
```

The `ng-app` directive identifies the root element of an AngularJS application.

AngularJS scans the relevant HTML content and evaluates expressions enclosed within double curly braces.

A normal AngularJS expression can look like:

```javascript
{{ 1 + 1 }}
```

AngularJS evaluates the expression and displays the result.

When untrusted input is processed as an AngularJS expression, an attacker may introduce an expression that invokes JavaScript functionality.

The vulnerable source and processing mechanism can be represented as:

**Source:** User-controlled search input.

**Expression processing:** AngularJS interpolation inside the `ng-app` application.

**Execution mechanism:** AngularJS expression evaluation.

The vulnerability follows this general flow:

```text
User-Controlled Search Input
            |
            v
      Server-Side Reflection
            |
            v
      HTML Response
            |
            v
       AngularJS ng-app
            |
            v
    Expression Interpolation
            |
            v
   Attacker-Controlled Expression
            |
            v
     JavaScript Execution
```

The application fails to distinguish ordinary user-controlled text from executable AngularJS expressions.

## Exploitation Steps

### 1. Identify the search functionality

Opened the PortSwigger Web Security Academy lab and located the application's search functionality.

Entered a random alphanumeric string into the search box.

Submitted the search request and observed how the application reflected the supplied value in the resulting page.

### 2. Inspect the HTML source

Opened the page source and searched for the submitted alphanumeric string.

Observed that the reflected search value was enclosed within an HTML element processed by AngularJS through the `ng-app` directive.

This indicated that the supplied content was being processed within an AngularJS application.

### 3. Understand AngularJS expression evaluation

Analyzed the role of the `ng-app` directive.

AngularJS processes expressions enclosed within double curly braces.

For example:

```javascript
{{ 1 + 1 }}
```

AngularJS evaluates this expression and produces the result `2`.

This behavior becomes dangerous when untrusted user input is inserted into content that AngularJS interprets as an expression.

The application encoded angle brackets and double quotes, but these protections did not prevent the injection of AngularJS expression syntax.

### 4. Construct the AngularJS expression payload

Entered the following payload into the search box:

```javascript
{{$on.constructor('alert(1)')()}}
```

The payload uses AngularJS expression evaluation and JavaScript's constructor property to invoke a function.

The expression can be understood in three parts.

**Part 1: Access the `$on` function**

```javascript
$on
```

Accesses the `$on` function available through the AngularJS scope.

**Part 2: Access the constructor**

```javascript
$on.constructor
```

Accesses the function constructor through the JavaScript function object.

**Part 3: Create and execute the function**

```javascript
$on.constructor('alert(1)')()
```

Creates a function containing the JavaScript expression `alert(1)` and immediately invokes the resulting function.

The complete expression is enclosed within AngularJS interpolation delimiters.

### 5. Verify JavaScript execution

Submitted the crafted expression through the application's search functionality.

AngularJS processed the reflected expression within the application identified by the `ng-app` directive.

The expression executed and triggered the `alert(1)` function in the browser.

The successful execution demonstrated the DOM-based XSS vulnerability.

The PortSwigger Web Security Academy lab confirmed successful completion.

## Root Cause

The primary root cause was the unsafe processing of user-controlled input inside an AngularJS application.

The application reflected search input into content that AngularJS interpreted as template expressions.

Since AngularJS evaluates expressions enclosed within double curly braces, attacker-controlled input could introduce executable expressions.

The application relied on HTML encoding of angle brackets and double quotes without considering the expression-evaluation behavior of the client-side framework.

This allowed AngularJS expression injection to result in JavaScript execution.

## Impact

An attacker exploiting this type of AngularJS expression injection vulnerability may be able to:

- Execute arbitrary JavaScript in another user's browser.
- Manipulate the application's DOM and displayed content.
- Perform unauthorized actions through the victim's authenticated session, depending on application protections.
- Access sensitive information exposed to client-side JavaScript.
- Display malicious content or conduct phishing attacks.
- Manipulate client-side application functionality.

The actual impact depends on the application's functionality, session protections, AngularJS implementation, browser security controls, and the information accessible to client-side JavaScript.

## Mitigation

- Avoid inserting untrusted user input into AngularJS templates or expressions.
- Never compile attacker-controlled input as an AngularJS template.
- Treat all user-controlled search parameters as untrusted data.
- Use safe data-binding approaches such as `ng-bind` when displaying plain text.
- Apply appropriate context-aware output encoding.
- Separate application data from executable template expressions.
- Keep AngularJS dependencies updated and avoid relying on the framework's historical sandbox as a security boundary.
- Implement a restrictive Content Security Policy (CSP) as an additional defensive layer.
- Review client-side template compilation and interpolation functionality for unsafe handling of user-controlled data.

## Tools Used

- Browser Developer Tools
- Browser Page Source Inspector
- PortSwigger Web Security Academy
- AngularJS

## Skills Practiced

- DOM-based XSS identification
- AngularJS framework analysis
- Understanding the `ng-app` directive
- AngularJS expression evaluation
- Client-side template injection
- JavaScript function constructor analysis
- HTML encoding limitations
- Expression-based JavaScript execution
- Source-to-sink analysis
- XSS payload construction

## Key Takeaways

- AngularJS expressions can introduce XSS when untrusted input is processed as executable template content.
- The `ng-app` directive identifies an AngularJS application and enables expression processing within its scope.
- Expressions enclosed within double curly braces are evaluated by AngularJS.
- HTML-encoding angle brackets and double quotes does not automatically prevent AngularJS expression injection.
- JavaScript function constructors can be abused when made accessible through unsafe expression evaluation.
- Client-side template injection is a distinct attack surface that requires framework-specific security analysis.
- User-controlled data should never be treated as executable template content.

---

**Status:** ✅ Solved

**Official Reference:** PortSwigger — DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
