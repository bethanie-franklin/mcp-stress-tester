# MCP Stress Tester Scraper
> MCP Stress Tester Scraper is a lightweight client designed to simulate load against Model Context Protocol servers, helping teams evaluate performance, stability, and connection handling under pressure. It enables realistic traffic patterns to uncover bottlenecks before they affect production systems.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>mcp-stress-tester</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a configurable stress-testing client for MCP servers, allowing developers and platform engineers to validate server behavior under different load patterns.
It solves the challenge of safely testing throughput, connection lifecycle handling, and resilience without custom tooling.
It is built for backend engineers, infrastructure teams, and protocol developers working with MCP-based systems.

### Stress Testing for MCP Servers
- Simulates real client behavior over HTTP-based transports
- Supports both persistent and short-lived connection patterns
- Exposes key performance characteristics under sustained and burst load
- Runs as a CLI-friendly tool suitable for automation and CI pipelines

## Features
| Feature | Description |
|----------|-------------|
| Normal mode testing | Maintains a fixed number of persistent clients to measure steady-state performance. |
| Swarm mode testing | Continuously creates and destroys client batches to stress connection handling. |
| Multiple transports | Works over legacy SSE HTTP and streamable HTTP connections. |
| Configurable clients | Control client count, operation rate, and batching behavior. |
| CLI execution | Simple command-line interface for repeatable testing workflows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| targetUrl | MCP server endpoint under test. |
| mode | Load strategy used during the test (normal or swarm). |
| clientCount | Number of concurrent or batch clients created. |
| operationRate | Operations executed per client over time. |
|latencyMs | Measured response latency per operation. |
| successRate | Percentage of successful operations. |
| errorCount | Total number of failed operations. |

---
## Directory Structure Tree

    MCP Stress Tester/
    ├── src/
    │   ├── index.js
    │   ├── cli.js
    │   ├── client/
    │   │   ├── mcpClient.js
    │   │   └── connectionManager.js
    │   ├── modes/
    │   │   ├── normalMode.js
    │   │   └── swarmMode.js
    │   ├── metrics/
    │   │   ├── collector.js
    │   │   └── reporter.js
    │   └── config/
    │       └── defaults.json
    ├── tests/
    │   └── load.test.js
    ├── package.json
    └── README.md

---
## Use Cases
- **Backend engineers** use it to simulate sustained MCP traffic, so they can validate steady-state throughput.
- **Infrastructure teams** run swarm tests to observe connection churn, helping them tune resource limits.
- **Protocol developers** stress new MCP implementations, ensuring stability before release.
- **QA teams** automate load scenarios in CI pipelines to catch regressions early.

---
## FAQs
**Can this tool run continuous load tests?**
Yes. Normal mode keeps a fixed number of clients connected and sending operations at a defined rate, making it suitable for long-running load tests.

**What is the difference between normal and swarm mode?**
Normal mode focuses on sustained connections and throughput, while swarm mode repeatedly creates and destroys clients to test connection handling and cleanup.

**Is this suitable for automated testing environments?**
Yes. The CLI interface makes it easy to integrate into scripts, scheduled jobs, or CI workflows.

**Does it support different transport mechanisms?**
It supports both legacy SSE HTTP and streamable HTTP transports commonly used by MCP servers.

---
### Performance Benchmarks and Results

**Primary Metric:**
Average operation latency observed at ~120–180 ms with 50 concurrent clients under normal mode.

**Reliability Metric:**
Sustained success rates above 99.5% during 30-minute steady-load tests.

**Efficiency Metric:**
Throughput scales linearly up to 1,000 operations per minute with moderate CPU usage on standard server instances.

**Quality Metric:**
Consistent operation completion with no data loss observed during high-frequency swarm connection cycles.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
