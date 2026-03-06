# Test Plan

The purpose of the test plan is to simulate concurrent user activity against a target API and observe system behavior under load.

Apache JMeter is used as the load generation tool.

## Test Objective

The objective of this test is to evaluate how the system behaves when multiple users send requests concurrently.

The following performance indicators are monitored:

- Request throughput
- Response time
- Error rate
- User concurrency

## Test Components

The JMeter test plan includes the following elements:

### Thread Group

The Thread Group defines how many virtual users are simulated and how requests are generated.

Typical parameters used in this lab include:

- Number of threads (users)
- Ramp-up period
- Loop count

These settings control how quickly load increases and how many requests are generated.

### HTTP Request Sampler

The HTTP Request sampler is responsible for sending requests to the target API endpoint.

Each simulated user sends HTTP requests according to the configuration defined in the test plan.

### Prometheus Listener

The Prometheus Listener exports performance metrics while the test is running.

Instead of only producing reports after the test finishes, this listener allows external systems to collect metrics in real time.

### Summary Report

The Summary Report listener provides basic aggregated statistics during the test, including:

- Average response time
- Minimum response time
- Maximum response time
- Error percentage