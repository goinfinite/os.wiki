Infinite OS provides configurable security rules for each mapping. These presets allow you to define rate limits, connection caps, and bandwidth throttling per IP address — helping to protect your applications from abuse or overuse while maintaining performance.

This page explains how to configure and understand the Security Rules available for your mappings within Infinite OS.

![mappings](https://github.com/user-attachments/assets/807521d8-08de-4521-b5c8-cb6885cdeb7a)

## 🔐 Overview of Security Presets

Each preset comes with predefined thresholds for rate limiting and bandwidth control:

| Preset     | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| **breezy**     | Minimal restrictions. Ideal for development or very low-risk environments. |
| **permissive** | Light protection. Suitable for general use without limiting normal traffic. |
| **reasonable** | Balanced security. Prevents abuse while minimizing false positives.         |
| **vigilant**   | Strict protection. Good for sensitive or resource-constrained services.     |
| **ironclad**   | Maximum restrictions. Use for highly critical apps or strict isolation.     |

Each preset applies specific limits in three key areas:

## 📊 1. Request Rate Limiting (RPS)

Controls how many **requests per second** a single IP can send.

| Field                        | Description                                                                      |
|------------------------------|----------------------------------------------------------------------------------|
| `Soft Limit` | Threshold before rate limiting is applied (burst allowance).                     |
| `Hard Limit` | Maximum allowed rate. Requests above this are dropped.     |
| `Max Requests Response Code` | The HTTP status shown when someone hits this limits. Defaults to `429`. |

**Example – `reasonable` preset**:

- Soft limit: `12 RPS` → allowed within burst window
- Hard limit: `16 RPS` → any requests above this are rejected
- Response Code: `429` → the HTTP status code for rejected connections

  ![rps](https://github.com/user-attachments/assets/08575ca1-697b-43e3-a22f-083ba7fad6da)

## 🔗 2. Connection Limit (Per IP)

Restricts the number of **concurrent TCP connections** from a single IP address.

| Field          | Description                                                                        |
|----------------|------------------------------------------------------------------------------------|
| `Max Connections` | Maximum number of simultaneous connections per IP. |
| `Max Connections Response Code` | The HTTP status shown when someone exceeds the connection limit. Defaults to `420`. |

**Example – `vigilant` preset**:

- Max Connections per IP = `6` → 7th connection from the same IP is blocked

  ![connection_limit](https://github.com/user-attachments/assets/a30751c9-cdcd-4be6-aa8f-3ef1f71f8e58)

## 📶 3. Bandwidth Throttling (Per Connection)

Controls how fast a single connection can transfer data and when throttling is applied.

| Field                        | Description                                                                  |
|------------------------------|------------------------------------------------------------------------------|
| `Bandwidth Limit per Connection` | The download speed limit per connection. |
| `Apply Bandwidth Limit After` | The threshold before the limit applies. |

**Example – `permissive` preset**:

- The first `32 MiB` are downloaded at full speed
- After that, speed is throttled to `16 MiB/s`

  ![bandwidth](https://github.com/user-attachments/assets/9f45cf60-bcee-408e-955c-26bba7662f25)

## 💡 Choosing the Right Preset

| Use Case                          | Recommended Preset |
|----------------------------------|---------------------|
| Development / testing            | `breezy`            |
| Small public websites / blogs    | `permissive`        |
| APIs / production web apps       | `reasonable`        |
| Admin panels / login endpoints   | `vigilant`          |
| Highly sensitive systems         | `ironclad`          |

---

## ⚙️ Technical Summary of NGINX Directives

> [!NOTE]
> Nerd alert: Those are the NGINX directives used under the hood, for those eager to feed the curiosity.

| NGINX Directive       | Purpose                                                           |
|-----------------------|-------------------------------------------------------------------|
| `limit_req`           | Controls request rate per IP                                     |
| `limit_conn`          | Controls max concurrent connections per IP                       |
| `limit_rate`          | Sets max download speed per connection (after threshold)         |
| `limit_rate_after`    | Sets how much data can be transferred before applying throttling |

