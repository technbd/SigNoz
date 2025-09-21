## SigNoz:
SigNoz is an open-source observability platform designed for monitoring applications and infrastructure. It serves as a cost-effective alternative to proprietary tools like Datadog and New Relic, unifying logs, metrics, traces, exceptions, and alerts into a single application. Native to OpenTelemetry, it enables developers and teams to monitor performance, troubleshoot issues, and gain deep insights into distributed systems without vendor lock-in. SigNoz is an open-source observability platform (like Datadog, New Relic, or Grafana Tempo + Loki + Prometheus combined).

_It helps you monitor applications by collecting and visualizing:_
- **Traces** (distributed request tracking)
- **Metrics** (performance numbers like CPU, memory, request rate, latency, errors, etc.)
- **Logs** (application/system logs)



### Key Features:
- **Metrics Dashboard** → Track latency, request counts, error rates.
- **Distributed Tracing** → See how requests flow across microservices.
- **Log Management** → Ingest and search application logs.
- **Alerting System** → Create alerts (integrates with Slack, PagerDuty, etc.).
- **OpenTelemetry Native** → No vendor lock-in; uses open standards.
- **ClickHouse Backend** → Stores data efficiently for high performance.
- **Web UI** → Access everything via a modern dashboard at `http://localhost:3301` (default).



### How SigNoz Works:
1. **Instrumentation**: Your app is instrumented with OpenTelemetry SDK or agent.
2. **Data Collection**: OTel Collector receives logs/metrics/traces.
3. **Storage**: Data is stored in ClickHouse (default DB).
4. **Visualization**: Query service + frontend show data in the SigNoz dashboard.
5. **Alerting**: Alert Manager triggers notifications when conditions are met.




### Deployment Options: 
- **Docker Compose** → Easiest way (multiple containers: frontend, collector, query service, clickhouse, etc.).
- **Kubernetes (Helm Chart)** → For production and scaling.
- **Bare Metal / Manual Install** → For advanced use cases.



### Prerequisites:
- A Linux or macOS machine. Microsoft Windows is not officially supported.
- Must manually **install Docker Engine before you run the install script**. The install script automatically installs Docker Engine on Linux.
- A minimum of 4GB of memory must be allocated to Docker.
- Git client
- Ensure that the open ports:
    - 3301 or 8080 → SigNoz Web UI
    - 4317 & 4318 → OpenTelemetry gRPC/HTTP receiver
    - 16686 → Jaeger UI (if enabled)
    - 9093 → Alertmanager
    - 9000 / 8123 → ClickHouse (internal use)



---
---


### Install SigNoz Using the Install Script:

```
git clone -b main https://github.com/SigNoz/signoz.git
```


_Clone the SigNoz repository and `signoz/deploy` directory by entering the following commands:_
```
cd signoz/deploy/
```


```
ll

drwxrwxr-x 6 uistl0 uistl0    78 Feb  9 18:53 common
drwxrwxr-x 4 uistl0 uistl0   185 Feb  9 18:53 docker
drwxrwxr-x 4 uistl0 uistl0   138 Feb  9 18:53 docker-swarm
-rwxrwxr-x 1 uistl0 uistl0 18186 Feb  9 18:53 install.sh
-rw-rw-r-- 1 uistl0 uistl0  1993 Feb  9 18:53 README.md
```



_Run the `install.sh` script:_
```
./install.sh
```




---
---




### Install SigNoz Using Docker Compose: (Recommended)

_Clone SigNoz Repository:_
```
git clone -b main https://github.com/SigNoz/signoz.git
```


_Clone the SigNoz repository and `signoz/deploy` directory by entering the following commands:_
```
cd signoz/deploy/docker
```


```
ll

drwxrwxr-x 4 uistl0 uistl0   73 Feb  9 18:53 clickhouse-setup
-rw-rw-r-- 1 uistl0 uistl0 9772 Feb  9 18:53 docker-compose.ha.yaml
-rw-rw-r-- 1 uistl0 uistl0 6846 Feb  9 18:53 docker-compose.testing.yaml
-rw-rw-r-- 1 uistl0 uistl0 6757 Feb  9 18:53 docker-compose.yaml
drwxrwxr-x 4 uistl0 uistl0   33 Feb  9 18:53 generator
-rw-rw-r-- 1 uistl0 uistl0 2969 Feb  9 18:53 otel-collector-config.yaml
```



_To install SigNoz, enter the `docker compose up` command, specifying the following:_
- `-f` : the path to your configuration file
- `-d` : to run containers in the background
- `--remove-orphans` : to remove orphaned containers. This flag ensures those unused containers are automatically removed.


```
docker compose up -d --remove-orphans
```



#### Verify the Installation:

```
docker ps -a

CONTAINER ID   IMAGE                                    COMMAND                  CREATED          STATUS                      PORTS                                                             NAMES
b83af23bcd23   signoz/signoz-otel-collector:v0.129.5    "/signoz-otel-collec…"   38 minutes ago   Up 35 minutes               0.0.0.0:4317-4318->4317-4318/tcp, [::]:4317-4318->4317-4318/tcp   signoz-otel-collector
3de79d449da4   signoz/signoz:v0.95.0                    "./signoz server --c…"   38 minutes ago   Up 36 minutes (healthy)     0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp                       signoz
f805da12fed2   signoz/signoz-schema-migrator:v0.129.5   "/signoz-schema-migr…"   38 minutes ago   Exited (0) 36 minutes ago                                                                     schema-migrator-async
5c2fe3e502fb   signoz/signoz-schema-migrator:v0.129.5   "/signoz-schema-migr…"   38 minutes ago   Exited (0) 36 minutes ago                                                                     schema-migrator-sync
743c4badd604   clickhouse/clickhouse-server:25.5.6      "/entrypoint.sh"         38 minutes ago   Up 37 minutes (healthy)     8123/tcp, 9000/tcp, 9009/tcp                                      signoz-clickhouse
dbf0fc470827   signoz/zookeeper:3.7.1                   "/opt/bitnami/script…"   38 minutes ago   Up 38 minutes (healthy)     2181/tcp, 2888/tcp, 3888/tcp, 8080/tcp                            signoz-zookeeper-1
8d448cecc930   clickhouse/clickhouse-server:25.5.6      "/entrypoint.sh bash…"   38 minutes ago   Exited (0) 38 minutes ago                                                                     signoz-init-clickhouse
```




#### Access SigNoz Dashboard:

Once the container is running, open your browser and go to: `http://your_ip:8080/`



---
---



### Install specific version of SigNoz:


```
git clone -b main https://github.com/SigNoz/signoz.git
```


```
cd signoz/deploy/
```



_This will show all branches available locally (on your machine), with an asterisk `*` indicating the current branch._
```
git branch


* main
```


_List All Branches (Local + Remote):_
```
git branch -a
```


_Checkout to the specific version tag. For example, to install SigNoz version v0.6.1:_
```
git checkout v0.6.1
```


```
git branch


* (HEAD detached at v0.6.1)
  main
```



_If switch `main` branch:_
```
git checkout main
```



_Run the install.sh script:_
```
./install.sh
```



---
---




### Set Up Infra Agent:

You can set up the Infra Agent to collect logs and metrics from your infrastructure. Change directory to `deploy/docker/generator/infra`: 

```
cd deploy/docker/generator/infra
```


```
docker compose up -d --remove-orphans
```


```
docker ps
```



### Set Up HOTRod Sample Application:

You can set up the HOTRod sample application to generate tracing data. Change directory to `deploy/docker/generator/hotrod`: 

```
cd deploy/docker/generator/hotrod
```



```
docker compose up -d
```





### Create a Simple NodeJS application:

```
git clone https://github.com/SigNoz/sample-nodejs-app.git
```


```
cd sample-nodejs-app
```



_Install all the required packages:_
```
npm i 
```



_To start the application and metrics collection, we will use the command:_
- IP of SigNoz: localhost (since we are running SigNoz on our local host)
- service.name: nodeJsApp (you can give whatever name suits you)


```
OTEL_EXPORTER_OTLP_ENDPOINT="<IP of SigNoz>:4317" OTEL_RESOURCE_ATTRIBUTES=service.name=nodeJsApp node -r ./tracing.js index.js
```


```
OTEL_EXPORTER_OTLP_ENDPOINT="localhost:4317" OTEL_RESOURCE_ATTRIBUTES=service.name=nodeJsApp node -r ./tracing.js index.js
```


Now the application should be running on port `9090` and can be accessed with the URL:

```
http://192.168.10.191:9090/hello
```




### Opentelemetry collector: 

```
wget https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.119.0/otelcol-contrib_0.119.0_linux_amd64.rpm
```


```
rpm -ivh otelcol-contrib_0.119.0_linux_amd64.rpm
```


```
systemctl status otelcol-contrib
```




### Links:
- [Signoz Install Docker Standalone](https://signoz.io/docs/install/docker/)
- [github.com | Signoz](https://github.com/signoz/signoz)
- [opentelemetry-collector-releases](https://github.com/open-telemetry/opentelemetry-collector-releases)


