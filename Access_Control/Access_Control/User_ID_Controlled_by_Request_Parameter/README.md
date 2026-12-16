# User ID Controlled by Request Parameter with Unpredictable User IDs

**Platform:** PortSwigger Web Security Academy

**Category:** Access Control

**Vulnerability:** IDOR (Insecure Direct Object Reference)


## 1. Lab Overview

This lab demonstrates how insecure direct object references can occur when an application relies on user-controlled identifiers without properly checking authorization.

## 2. Objective

Understand how account identifiers are used in HTTP requests and why unpredictable identifiers alone do not provide sufficient access control.

## 3. Tools Used

- Burp Suite Community Edition
- Burp's built-in browser
- PortSwigger Web Security Academy

## 4. Investigation

### Step 1: Open the lab

Opened the PortSwigger lab in Burp Suite's built-in browser.

### Step 2: Authenticate

Logged in using the provided Wiener test account.

### Step 3: Inspect HTTP requests

Used Burp Suite Proxy HTTP history to identify the `/my-account` request.

### Step 4: Examine the account identifier

Identified Wiener's UUID in the `id` query parameter.

### Step 5: Identify another user identifier

Inspected the HTML source of a blog post and found Carlos's UUID in the author link.

### Step 6: Use Burp Repeater

Sent Wiener's original account request using Burp Repeater and received an HTTP 200 OK response.
## Screenshots

### 1. Screenshot
![Screenshot 1](./1.png)

### 2. Screenshot
![Screenshot 2](./2.png)

### 3. Screenshot
![Screenshot 3](./3.png)

### 4. Screenshot
![Screenshot 4](./4.png)

### 5. Screenshot
![Screenshot 5](./5.png)
