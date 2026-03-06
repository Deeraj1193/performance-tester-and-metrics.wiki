# Performance Tester and Metrics

This wiki documents the architecture, setup, and results of the **Performance Testing Lab** project.

The project demonstrates how Apache JMeter can be integrated with Prometheus and Grafana to enable **real-time performance monitoring during load testing**.

Instead of relying only on static reports generated after a test finishes, this setup provides continuous visibility into system behavior while the test is running.

The monitoring pipeline collects and visualizes metrics such as:

- Requests per second
- Average response time
- Error rate
- Active user threads

---

## Technology Stack

- Apache JMeter — load generation
- Prometheus — metrics scraping and storage
- Grafana — metrics visualization
- Docker — containerized monitoring environment

---

## Wiki Contents

The following pages explain different parts of the project:

• **Architecture** — explains the system design and data flow  
• **Test Plan** — describes the load testing configuration  
• **Monitoring Setup** — explains how Prometheus and Grafana are configured  
• **Performance Results** — discusses the metrics observed during the test  

---

## Repository

The source repository contains:

- JMeter test plan
- Prometheus configuration
- Docker setup
- Dashboard screenshots