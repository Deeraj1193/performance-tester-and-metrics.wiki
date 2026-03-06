# Architecture

This project implements a simple performance testing and monitoring pipeline that integrates load generation with real-time observability.

The architecture consists of four main components:

1. Apache JMeter
2. Prometheus Listener (metrics exporter)
3. Prometheus server
4. Grafana dashboard

Each component has a specific role in the system.

## Apache JMeter

Apache JMeter is used as the load generation tool. It simulates multiple concurrent users sending HTTP requests to the target API endpoint.

The JMeter test plan contains the following components:

- Thread Group for defining the number of simulated users
- HTTP Request sampler to send requests to the target API
- Prometheus Listener plugin to export performance metrics
- Summary Report and result listeners for basic reporting

During the execution of the test plan, JMeter records metrics such as response times, request counts, thread activity, and errors.

## Prometheus Listener

The Prometheus Listener plugin acts as a metrics exporter for JMeter.

Instead of storing performance metrics locally, this plugin exposes them through an HTTP endpoint.

Metrics endpoint:

http://localhost:9270/metrics

This endpoint contains structured metric data that can be scraped by Prometheus.

Examples of exported metrics include:

- jmeter_requests_total
- jmeter_response_time
- jmeter_errors_total
- jmeter_threads

## Prometheus Server

Prometheus is responsible for collecting metrics from the exporter.

It periodically scrapes the metrics endpoint exposed by JMeter and stores the data in its time-series database.

The scraping behavior is configured in the Prometheus configuration file:

prometheus.yml

Prometheus continuously pulls metrics from the exporter while the load test is running.

## Grafana

Grafana is used to visualize the collected metrics.

Grafana connects to Prometheus as a data source and queries the metrics using PromQL.

The dashboards built in this project display:

- Requests per second
- Average response time
- Error rate
- Active users

This allows real-time observation of system behavior during performance testing.