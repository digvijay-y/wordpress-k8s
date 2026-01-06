# Required Metrics

## WordPress Metrics
- PHP-FPM active processes
- Database connection pool usage
- WordPress response time
- WordPress error rate

## Nginx Metrics
- Total Request Count: nginx_http_requests_total
- Total 5xx Errors: nginx_http_requests_total
- Request rate: rate(nginx_http_requests_total[5m])
- Active connections: nginx_connections_active

## Container Metrics
- Pod CPU utilization: container_cpu_usage_seconds_total
- Pod memory usage: container_memory_usage_bytes
- Pod restart count: kube_pod_container_status_restarts_total
- Pod status: kube_pod_status_phase
