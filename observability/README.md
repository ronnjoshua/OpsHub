# Observability

The first monitoring exercise will answer whether the health service is reachable. Use a separate HTTP probe to measure the endpoint. A successful Prometheus scrape alone only shows that the metrics target responded.

Keep reusable scrape configuration, alert rules and exported dashboards here. Use synthetic data and exclude local storage volumes.
