In this section we discuss about our todo app audits.
### Audits Runtime Settings

* URL: http://127.0.0.1:5500/todo-list-app/index.html.
* Device: Emulated Nexus 5X.
* Network throttling: 150 ms TCP RTT, 1,638.4 Kbps throughput (Simulated).
* CPU throttling: 4x slowdown (Simulated).
* User agent (host):Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.97 Safari/537.36.
* User agent (network): Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5 Build/MRA58N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3694.0 Mobile Safari/537.36 Chrome-Lighthouse
* CPU/Memory Power:620

### Audits Results
### A-Summary

The range time of recording:26ms~346ms
* Page Loading time (milliseconds): 43ms
* Scripting time(milliseconds): 129 ms
* Rendering time(milliseconds): 5ms
* Painting: 1ms
* System : 95ms
* Idle: 46 ms.
* Total:319 ms.
(summary pic and overview pic)

### B-Performance

According the Lighthouse Audits ,the performance of the todo app is 99 based on the Audits Runtime Settings mentioned above.

**B-1 Metrics**

* First Contentful Paint: 1.7s
* Speed Index: 1.7s
* Time to Interactive: 1.7s
* First Meaningful Paint: 1.7s
* First CPU Idle: 1.7s
* Max Potential First Input Dela: 70ms.

**B-2 Opportunity**

Eliminate render-blocking resources
Resources are blocking the first paint of the page. 

Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.

### C-Accessibility 

  **C-1 Accessibility score : 60**

Names and labels are opportunities to improve the semantics of the controls in the application. This may enhance the experience for users of assistive technology, like a screen reader.

   **C-2 Opportunity**

Form elements do not have associated labels.

Labels ensure that form controls are announced properly by assistive technologies, like screen readers.

Failing Elements:
`input.new-todo`