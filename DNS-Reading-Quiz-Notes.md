# DNS (Domain Name System)

## Core Function
- DNS translates a domain name into an IP address  


## Why It’s Important
- Very important and often overlooked  
- Without it, the internet would collapse  
- There is a “.” after `.com` (e.g., `www.example.com.`)  
- This represents the root of the Internet’s namespace  

## How It Works
- Your OS and browser first determine if they already know the website  
- It could be stored in memory (cache)  
- The resolving name server is the workhorse of the DNS lookup  
- It is configured either manually or automatically within your OS  

## DNS Characteristics
- Fast and efficient  
# DNS Hierarchy and Servers

## DNS Hierarchy
- **Root (`.`)** – The starting point of DNS.
- **Top-Level Domains (TLDs)** – Examples: `.com`, `.net`, `.edu`.
- **Second-Level Domains (SLDs)** – The name you register, e.g. `jacob` in `jacob.net`.
- **Subdomains** – Extensions of your SLD, e.g. `www.jacob.net`, `mail.jacob.net`.

## DNS Servers
- **Root Servers** – Direct resolvers to the correct TLD servers.
- **TLD Servers** – Handle domains under their TLD (e.g. `.com`, `.net`).  
  - Example: the **.net TLD servers** know which authoritative servers control `jacob.net`.
- **Authoritative Servers** – The final source of truth for a domain.  
  - Store DNS records like A, MX, CNAME, and define subdomains.  
- **Domain Registrars** – Where you register your SLD (like `jacob.net`).  
  - They tell the TLD servers which authoritative servers are responsible for your domain.

---

## Example: Resolving `www.jacob.net`

```text
# DNS Resolution Journey for `www.jacob.net`

Here’s the flow of how a DNS query works, layer by layer:

```text
                           (root)
                             │
                  "Who handles .net domains?"
                             │
                ┌────────────┴────────────┐
                │                         │
              (.com)                   (.net)   <── TLD Name Servers
                                           │
                     "Who is authoritative for jacob.net?"
                                           │
                                     jacob.net
                                (Authoritative NS)
                                           │
                     "What is the A record for www.jacob.net?"
                                           │
                         ┌─────────────────┴─────────────────┐
                         │                                   │
        www.jacob.net (A record → IP)           mail.jacob.net (MX record → mail server)

```

# Common DNS Records

## A Record (Address Record)
- Maps a **domain name** to an **IPv4 address**.
- Example:  
  `www.jacob.net → 192.0.2.1`
- Used so browsers know which server to connect to when you type a domain.

## MX Record (Mail Exchange Record)
- Tells the world **which mail server handles email** for your domain.
- Example:  
  `jacob.net → mail server at mail.jacob.net`
- Often has a **priority number** (lower number = higher priority).
  - Example:  
    ```
    10 mail1.jacob.net
    20 mail2.jacob.net
    ```
    If `mail1` is down, mail gets delivered to `mail2`.

---

## How They Fit In
- **A Record**: Directs web traffic to your website’s IP.  
- **MX Record**: Directs email traffic to your mail servers.  

Both of these live in the **authoritative DNS zone file** for your domain.

---

*Typed by me but organized using ChatGPT*  
