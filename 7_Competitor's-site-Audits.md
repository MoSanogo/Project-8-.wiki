In this section we discuss about competitor's site Audits.
### Audits Runtime Settings

* URL: http://todolistme.net/.
* Device: Emulated Nexus 5X.
* Network throttling: 150 ms TCP RTT, 1,638.4 Kbps throughput (Simulated).
* CPU throttling: 4x slowdown (Simulated).
* User agent (host):Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.97 Safari/537.36.
* User agent (network): Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5 Build/MRA58N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3694.0 Mobile Safari/537.36 Chrome-Lighthouse.
* CPU/Memory Power: 678.

### Audits Results
### A_Summary

The range time of recording:0~45.04 s
* Page Loading time (milliseconds): 100 ms.
* Scripting time(milliseconds): 3767 ms.
* Rendering time(milliseconds): 292 ms.
* Painting: 823 ms.
* System : 2028 ms.
* Idle: 38029 ms.
* Total:45040 ms.
(summary pic and overview pic)

### B_Performance

According the Lighthouse Audits ,the performance of the competitor's site is **79** based on the Audits Runtime Settings mentioned above.

**B_1 Metrics**

* First Contentful Paint: 1.4 s.
* Speed Index: 3.9 s.
* Time to Interactive: 5.8 s.
* First Meaningful Paint: 1.5 s.
* First CPU Idle: 5.5 s.
* Max Potential First Input Dela: 620 ms.

**B_2 Opportunity**

* Preconnect to required origins. 

### C_Accessibility 

  **C_1 Accessibility score : 38**

   **C_2 Opportunity**
* Background and foreground colors do not have a sufficient contrast ratio.

* [id] attributes on the page are not unique.

* `<frame> or <iframe>` elements do not have a title.

* Image elements do not have [alt] attributes.

* Form elements do not have associated labels.

* `<html>` element does not have a [lang] attribute.



### D_Best Practices.


  **D_1 Best Practices score : 71**

  **D_2 Opportunity**

* The competitor's app does not use HTTPS .

All sites should be protected with HTTPS, even ones that don't handle sensitive data.

* It does not use HTTP/2 for all of its resources.

* Uses document.write().
For users on slow connections, external scripts dynamically injected via `document.write()` can delay page load by tens of seconds.

* It includes front-end JavaScript libraries with known security vulnerabilities such as jQuery@2.2.4(Vulnerability Count:2).
### E_SEO

  **E_1 SEO : 64**

  **E_2 Opportunity**

* The competitor app does not have a <meta name="viewport"> tag with width or initial-scale.

* The app doesn't use legible font sizes.
* Tap targets are not sized appropriately.
* The does not have a meta description.
* Image elements do not have [alt] attributes.
