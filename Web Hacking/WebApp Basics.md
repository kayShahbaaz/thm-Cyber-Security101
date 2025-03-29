# Web Application Basics - THM Cyber Security 101

## By completing this room, you will:

- Understand what a web application is and how it runs in a web browser.
- Break down the components of a URL and see how it helps access web resources.
- Learn how HTTP requests and responses work.
- Get familiar with the different types of HTTP request methods.
- Understand what different HTTP response codes mean.
- Check out how HTTP headers work and why they matter for security.

---

## WebApp Overview

- Consider an analogy of a web application as a planet.
- Astronauts travel to the planet to explore its surface, similar to how someone uses a web browser to explore or browse a web application.
- Although we only see the surface of a planet, a lot is going on under the surface.
- You can imagine the whole planet as a web server with many things going on under the surface of the web server, yet all we can usually see is the surface of web pages or apps.
- We will now explore the various components that make up a web application.

---

## Front End

**HTML, CSS, and JavaScript**

- **HTML (Hypertext Markup Language):**
  - It could be compared to simple organisms living on the planet; these organisms have DNA, which is the instructions for how simple organisms are put together.

- **CSS (Cascading Style Sheets):**
  - These could be compared to the parts of DNA that describe the colour, shape, size, and texture of the simple organism.

- **JS (JavaScript):**
  - JavaScript can be considered the brain of an advanced organism, which allows decisions to be made based on what and how something interacts with it.

---

## Back End

**Web Server, Database, or WAF**

- The Back End of a web application is things you don't see within a web browser but are important for the web application to work.
- Databases, and many other Infrastructure components underpinning Web Applications, such as web servers, application servers, storage, various networking devices, and other software that support the web application.
- **WAF (Web Application Firewall)** is an optional component for web applications.

---

## Uniform Resource Locator (URL)

![alt text](images/image.png)

```
http://user:password@tryhackme.com:80/view-room?id=1#task3
```

| Part         | Example               | Description                          |
|--------------|-----------------------|--------------------------------------|
| Scheme       | `http`                | The protocol being used              |
| User         | `user:password`       | Optional credentials                 |
| Host/Domain  | `tryhackme.com`       | The name of the web server           |
| Port         | `80`                  | The port to connect on               |
| Path         | `view-room`           | The resource on the server           |
| Query String | `?id=1`               | Optional extra parameters            |
| Fragment     | `#task3`              | Reference to a location on the page  |


---

## HTTP Messages

**Example HTTP Request:**
![alt text](images/image-1.png)
```
POST /login HTTP/1.1
Host: tryhackme.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 33
```

---

## HTTP Request: Request Line and Method

- Since these requests are often the first point of contact between the user and the web server, knowing how they work is super important.
![alt text](images/image-2.png)
**Request Line Format:**

```
GET /user/login.html HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0
Accept: */*
Accept-Language: en-US,en;q=0.5
Connection: keep-alive
```

- HTTP request showing the key parts like the method (e.g., GET or POST), path (e.g., /login), and version (e.g., HTTP/1.1).
- These elements make up the basics of how a client (user) communicates with a server.
- **Request Line:** First line, `METHOD /path HTTP/version`

> Refer: htb-BBH/WebRequest/HTTP Methods and Codes

---

## HTTP Request Methods

### GET
- Used to fetch data from the server without making any changes.
- Avoid putting sensitive info like tokens or passwords in GET requests since they can show up as plaintext.

### POST
- Sends data to the server, usually to create or update something.
- Reminder! Always validate and clean the input to avoid attacks like SQL injection or XSS.

### PUT
- Replaces or updates something on the server.
- Reminder! Make sure the user is authorised to make changes before accepting the request.

### DELETE
- Removes something from the server.
- Reminder! Just like with PUT, make sure only authorised users can delete resources.

---

Besides these common methods, there are a few others used in specific cases:

### PATCH
- Updates part of a resource.
- It's useful for making small changes without replacing the whole thing, but always validate the data to avoid inconsistencies.

### HEAD
- Works like GET but only retrieves headers, not the full content.
- It's handy for checking metadata without downloading the full response.

### OPTIONS
- Tells you what methods are available for a specific resource, helping clients understand what they can do with the server.

### TRACE
- Similar to OPTIONS, it shows which methods are allowed, often for debugging.
- Many servers disable it for security reasons.

### CONNECT
- Used to create a secure connection, like for HTTPS.
- It's not as common but is critical for encrypted communication.

---

## HTTP Version

The HTTP version shows the protocol version used to communicate between the client and server. Here's a quick rundown of the most common ones:

- **HTTP/0.9 (1991)**
  - The first version, only supported GET requests.

- **HTTP/1.0 (1996)**
  - Added headers and better support for different types of content, improving caching.

- **HTTP/1.1 (1997)**
  - Brought persistent connections, chunked transfer encoding, and better caching. It's still widely used today.

- **HTTP/2 (2015)**
  - Introduced features like multiplexing, header compression, and prioritisation for faster performance.

- **HTTP/3 (2022)**
  - Built on HTTP/2, but uses a new protocol (QUIC) for quicker and more secure connections.

Although HTTP/2 and HTTP/3 offer better speed and security, many systems still use HTTP/1.1 because it's well-supported and works with most existing setups.

However, upgrading to HTTP/2 or HTTP/3 can provide significant performance and security improvements as more systems adopt them.

---

## HTTP Request: Headers and Body

Request Headers allow extra information to be conveyed to the web server about the request.

### Common Request Headers

| Request Header | Example                                                                     | Description                                                          |
|----------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------|
| Host           | `Host: tryhackme.com`                                                       | Specifies the name of the web server the request is for.             |
| User-Agent     | `User-Agent: Mozilla/5.0`                                                   | Shares information about the web browser the request is coming from. |
| Referer        | `Referer: https://tryhackme.com`                                            | Indicates the URL from which the request came from.                  |
| Cookie         | `Cookie: user_type=student; room=introtowebapplication; room_status=in_progress` | Information the web server previously asked the web browser to store and held in secret. |
| Content-Type   | `Content-Type: application/json`                                            | Describes what type or format of data is in the request.             |

---

## Request Body

In HTTP requests such as POST and PUT, where data is sent to the web server as opposed to requested from the web server, the data is located inside the HTTP Request Body.

The formatting of the data can take many forms, but some common ones are URL Encoded, Form Data, JSON, or XML.

---

### URL Encoded (`application/x-www-form-urlencoded`)

- A format where data is structured in pairs of key and value where `(key=value)`.
- Multiple pairs are separated by an `&` symbol, such as `key1=value1&key2=value2`.
- Special characters are percent-encoded.

```
POST /profile HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 33

name=Aleksandra&age=27&country=US
```

---

### Form Data (`multipart/form-data`)

- Allows multiple data blocks to be sent where each block is separated by a boundary string.
- The boundary string is the defined header of the request itself.
- This type of formatting can be used to send binary data, such as when uploading files or images to a web server.

```
POST /upload HTTP/2
Host: tryhackme.com
User-Agent: Mozilla/5.0
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZuOgWV

----WebKitFormBoundary7MA4YWxkTrZuOgWV
Content-Disposition: form-data; name="username"

aleksandra
----WebKitFormBoundary7MA4YWxkTrZuOgWV
Content-Disposition: form-data; name="profile_pic"; filename="aleksandra.jpg"
Content-Type: image/jpeg

[Binary Data Here representing the image]
----WebKitFormBoundary7MA4YWxkTrZuOgWV--
```

---

### JSON (`application/json`)

- In this format, the data can be sent using the JSON (JavaScript Object Notation) structure.
- Data is formatted in pairs of `name : value`. Multiple pairs are separated by commas, all contained within curly braces `{ }`.

```
POST /api/user HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0
Content-Type: application/json
Content-Length: 62

{
  "name": "Aleksandra",
  "age": 27,
  "country": "US"
}
```

---

### XML (`application/xml`)

- In XML formatting, data is structured inside labels called tags, which have an opening and closing.
- These labels can be nested within each other.
- You can see in the example below the opening and closing of the tags to send details about a user called Aleksandra.

```
POST /api/user HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0
Content-Type: application/xml
Content-Length: 124

<user>
  <name>Aleksandra</name>
  <age>27</age>
  <country>US</country>
</user>
```

---

## HTTP Response: Status Line and Status Codes

- When you interact with a web application, the server sends back an HTTP response to let you know whether your request was successful or something went wrong.
- These responses include a status code and a short explanation (called the Reason Phrase) that gives insight into how the server handled your request.

### Status Codes and Reason Phrases

The Status Code is the number that tells you if the request succeeded or failed, while the Reason Phrase explains what happened.

These codes fall into five main categories:

- **Informational Responses (100-199)**
  - These codes mean the server has received part of the request and is waiting for the rest.
  - It's a "keep going" signal.

- **Successful Responses (200-299)**
  - These codes mean everything worked as expected.
  - The server processed the request and sent back the requested data.

- **Redirection Messages (300-399)**
  - These codes tell you that the resource you requested has moved to a different location, usually providing the new URL.

- **Client Error Responses (400-499)**
  - These codes indicate a problem with the request.
  - Maybe the URL is wrong, or you're missing some required info, like authentication.

- **Server Error Responses (500-599)**
  - These codes mean the server encountered an error while trying to fulfil the request.
  - These are usually server-side issues and not the client's fault.

### Common Status Codes

| Code | Meaning             | Description                                                                                          |
|------|---------------------|------------------------------------------------------------------------------------------------------|
| 100  | Continue            | The server got the first part of the request and is ready for the rest.                              |
| 200  | OK                  | The request was successful, and the server is sending back the requested resource.                   |
| 301  | Moved Permanently   | The resource you're requesting has been permanently moved to a new URL. Use the new URL from now on. |
| 404  | Not Found           | The server couldn't find the resource at the given URL. Double-check that you've got the right address. |
| 500  | Internal Server Error | Something went wrong on the server's end, and it couldn't process your request.                   |

---

## HTTP Response: Headers and Body
![alt text](images/image-3.png)
**Example HTTP Response:**

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 34
Date: Wed, 29 Aug 2024 12:00:00 GMT

{
  "message": "Login successful!",
  "status": "success"
}
```

Common response key headers like `Content-Type`, `Content-Length`, and `Date` give us important details about the response the server sends back.

### Other Common Response Headers

- **Set-Cookie:**
  - Example: `Set-Cookie: sessionId=38af1337es7a8`
  - This one sends cookies from the server to the client, which the client then stores and sends back with future requests.
  - To keep things secure, make sure cookies are set with the `HttpOnly` flag (so they can't be accessed by JavaScript) and the `Secure` flag (so they're only sent over HTTPS).

- **Cache-Control:**
  - Example: `Cache-Control: max-age=600`
  - This header tells the client how long it can cache the response before checking with the server again.
  - It can also prevent sensitive info from being cached if needed (using `no-cache`).

- **Location:**
  - Example: `Location: /index.html`
  - This one's used in redirection (3xx) responses.
  - It tells the client where to go next if the resource has moved.
  - If users can modify this header during requests, be careful to validate and sanitise it — otherwise, you could end up with open redirect vulnerabilities, where attackers can redirect users to harmful sites.

### Response Body

- The HTTP response body is where the actual data lives — things like HTML, JSON, images, etc., that the server sends back to the client.
- To prevent injection attacks like Cross-Site Scripting (XSS), always sanitise and escape any data (especially user-generated content) before including it in the response.

---

## Security Headers

We will now dig deeper into the following security headers:

- Content-Security-Policy (CSP)
- Strict-Transport-Security (HSTS)
- X-Content-Type-Options
- Referrer-Policy

> You can use a site like https://securityheaders.io/ to analyse the security headers of any website.

---

### Content-Security-Policy (CSP)

- A CSP header is an additional security layer that can help mitigate against common attacks like Cross-Site Scripting (XSS).
- Malicious code could be hosted on a separate website or domain and injected into the vulnerable website.
- A CSP provides a way for administrators to say what domains or sources are considered safe and provides a layer of mitigation to such attacks.
- Within the header itself, you may see properties such as `default-src` or `script-src` defined and many more.
- Each of these give an option to an administrator to define at various levels of granularity, what domains are allowed for what type of content.

**Example CSP header:**

```
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.tryhackme.com; style-src 'self'
```

We see the use of:

- **`default-src`** — which specifies the default policy of `self`, which means only the current website.
- **`script-src`** — which specifies the policy for where scripts can be loaded from, which is `self` along with scripts hosted on `https://cdn.tryhackme.com`.
- **`style-src`** — which specifies the policy for where CSS style sheets can be loaded from the current website (`self`).

---

### Strict-Transport-Security (HSTS)

- The HSTS header ensures that web browsers will always connect over HTTPS.

**Example HSTS header:**

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

Breakdown by directive:

- **`max-age`** — This is the expiry time in seconds for this setting.
- **`includeSubDomains`** — An optional setting that instructs the browser to also apply this setting to all subdomains.
- **`preload`** — This optional setting allows the website to be included in preload lists. Browsers can use preload lists to enforce HSTS before even having their first visit to a website.

---

### X-Content-Type-Options

- The `X-Content-Type-Options` header can be used to instruct browsers not to guess the MIME type of a resource but only use the `Content-Type` header.

**Example:**

```
X-Content-Type-Options: nosniff
```

Breakdown by directive:

- **`nosniff`** — This directive instructs the browser not to sniff or guess the MIME type.

---

### Referrer-Policy

- This header controls the amount of information sent to the destination web server when a user is redirected from the source web server, such as when they click a hyperlink.
- The header is available to allow a web administrator to control what information is shared.

**Examples:**

```
Referrer-Policy: no-referrer
Referrer-Policy: same-origin
Referrer-Policy: strict-origin
Referrer-Policy: strict-origin-when-cross-origin
```

Breakdown by directive:

- **`no-referrer`** — This completely disables any information being sent about the referrer.

- **`same-origin`** — This policy will only send referrer information when the destination is part of the same origin.
  - This is helpful when you want referrer information passed when hyperlinks are within the same website but not outside to external websites.

- **`strict-origin`** — This policy only sends the referrer as the origin when the protocol stays the same.
  - So, a referrer is sent when an HTTPS connection goes to another HTTPS connection.

- **`strict-origin-when-cross-origin`** — This is similar to `strict-origin` except for same-origin requests, where it sends the full URL path in the origin header.

---
_@kayShahbaaz_