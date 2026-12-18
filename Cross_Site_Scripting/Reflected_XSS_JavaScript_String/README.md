# Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded

## Platform
PortSwigger Web Security Academy

## Category
Cross-Site Scripting (XSS)

## Vulnerability
Reflected Cross-Site Scripting (JavaScript String Context)

## Tools Used
- Burp Suite Community Edition
- Web browser
- PortSwigger Web Security Academy

##step-by-Step Walkthrough

##Step 1: Access the Lab

I opened the PortSwigger Web Security Academy lab and connected to burp suite then search anything
and use Burp to intercept the search request and send it to Burp Repeater.

![Step 1 - Access the Lab](./1.png)

##Step 2: Complete the Lab

I replace my input by '-alert(1)-' then send it to see it's response then copy the URL

![Step 2 - Complete the Lab](./2.png)
