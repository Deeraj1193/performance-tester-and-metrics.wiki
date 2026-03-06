# Monitoring Setup

The monitoring stack for this project consists of Prometheus and Grafana running inside Docker containers.

This setup allows performance metrics to be collected and visualized during the execution of the load test.

## Docker Environment

Prometheus and Grafana are deployed using Docker containers defined in the docker-compose.yml file.

Docker allows the monitoring components to run in isolated environments without requiring manual installation.

The services are started using:

docker compose up -d

This command launches both Prometheus and Grafana.

## Prometheus Configuration

Prometheus scrapes metrics from the JMeter Prometheus Listener exporter.

The scraping configuration is defined in the prometheus.yml file.

Prometheus periodically collects metrics from the exporter endpoint and stores them in its internal time-series database.

## Grafana Configuration

Grafana connects to Prometheus as a data source.

Once the connection is configured, Grafana can query metrics using PromQL.

The dashboard created in this project displays key performance indicators during the load test.

## Real-Time Monitoring

The integration between JMeter, Prometheus, and Grafana allows performance metrics to be visualized in real time.

This provides immediate feedback during test execution and allows engineers to observe system behavior as load increases.