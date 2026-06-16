# Monitoring and Alerting with Prometheus and Grafana

## Objective

This project demonstrates the basics of monitoring and observability using Prometheus and Grafana.

## What is Prometheus?

Prometheus is an open-source monitoring and alerting toolkit used to collect and store metrics from applications and infrastructure.

## What is Grafana?

Grafana is an open-source visualization platform used to create dashboards and display metrics collected by Prometheus.

## Project Files

### prometheus.yml

Defines the Prometheus scrape configuration.

### grafana-dashboard.json

Represents a simple Grafana dashboard used to visualize application metrics.

## Monitoring Workflow

1. Prometheus collects metrics from applications.
2. Metrics are stored in the Prometheus time-series database.
3. Grafana connects to Prometheus as a data source.
4. Dashboards display CPU, memory, and application metrics.

## Example Prometheus Commands

```bash
prometheus --config.file=prometheus.yml
```

## Example Metrics

* CPU Usage
* Memory Usage
* Request Count
* Response Time

## What I Learned

* Fundamentals of monitoring and observability
* Prometheus configuration and metric collection
* Grafana dashboards and visualization
* Monitoring workflows in cloud-native environments

## Challenges Faced

Understanding monitoring concepts, metric collection, and dashboard visualization was initially challenging. Through studying Prometheus and Grafana architecture, I gained a better understanding of observability in modern applications.
