# docker-k6-grafana-influxdb
Demonstrates how to run load tests with K6, Grafana and InfluxDB.

# Run Project
docker-compose up -d influxdb grafana

docker-compose run k6 run /scripts/stress-test.js


Grafana Url
http://localhost:3000/

Influx DB Url 
http://localhost:8888/



# Dashboards
Grafana dashboard here:
https://grafana.com/grafana/dashboards/2587


