# Loki

## Goal

Learn how `Loki` works in `k8s` and test it out for yourself.

## Prerequisites

A `k8s` cluster.

## What we have

Let's start with a testing deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: testapp
  namespace: testapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: testapp
  template:
    metadata:
      labels:
        app: testapp
    spec:
      containers:
        - name: testapp
          image: hashicorp/http-echo:latest
          args:
            - "-text=Test App is Working!"
          ports:
          - containerPort: 5678
```
, a service:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: testapp-service
  namespace: testapp
  labels:
    app: testapp
spec:
  type: LoadBalancer
  selector:
    app: testapp
  ports:
    - name: http
      port: 80
      targetPort: 5678
```
, and a namespace:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp
```
If the yaml file is found in a directory named *testapp*, we can add it and other future yaml files to the cluster with the following command:
```sh
kubectl apply -f testapp
```

## Basic understanding

`Loki` is a log aggregation system designed to be cost-effective and easy to operate. Unlike traditional log management systems that index the full text of logs, `Loki` only indexes metadata (labels) about the logs, making it much more efficient and cheaper to run.
`Loki` serves as the storage and query engine, it receives logs from various sources, compresses and stores them, and provides a powerful API for searching and retrieving logs when requested. However, `Loki` does not actively collect or scrape logs from your applications, it simply waits to receive them.

Now that we know that `Loki` does not scrape for data, it needs other components to push data into it. `Alloy` is the current recommendation, especially if you work with the `grafana` ecosystem. Another good option is `Fluent Bit`.

Now we know how to get the data, and `Loki` stores it and can query it. If we want some UI to visualize data and make querying easier, we can install `grafana` for this purpose.

## Setting up Loki

Let's first create a namespace for logging:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: logging
```
, and apply it:
```sh
kubectl apply -f logging/namespace.yaml
```

`Loki` can be found in a Helm repository. Let’s add it:
```sh
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

Let's see what versions are available for `Loki` by running:
```sh
helm search repo grafana/loki --versions
```
, which will give us something like:
```sh
NAME                        	CHART VERSION	APP VERSION	DESCRIPTION
grafana/loki                	6.53.0       	3.6.5      	Helm chart for Grafana Loki and Grafana Enterpr...
grafana/loki                	6.52.0       	3.6.4      	Helm chart for Grafana Loki and Grafana Enterpr...
grafana/loki                	6.51.0       	3.6.4      	Helm chart for Grafana Loki and Grafana Enterpr...
grafana/loki                	6.50.0       	3.6.3      	Helm chart for Grafana Loki and Grafana Enterpr...
```

Let's create a configuration yaml file for the `Helm` chart according to [official documentation](https://grafana.com/docs/loki/latest/setup/install/helm/install-scalable/):
```yaml
  loki:
    schemaConfig:
      configs:
        - from: "2024-04-01"
          store: tsdb
          object_store: s3
          schema: v13
          index:
            prefix: loki_index_
            period: 24h
    ingester:
      chunk_encoding: snappy
    querier:
      # Default is 4, if you have enough memory and CPU you can increase, reduce if OOMing
      max_concurrent: 4
    pattern_ingester:
      enabled: true
    limits_config:
      allow_structured_metadata: true
      volume_enabled: true

  deploymentMode: SimpleScalable

  backend:
    replicas: 2
  read:
    replicas: 2
  write:
    replicas: 3 # To ensure data durability with replication

  # Enable minio for storage
  minio:
    enabled: true

  gateway:
    service:
      type: LoadBalancer
```
Now we can install the `Loki` helm chart:
```sh
helm install loki grafana/loki \
  --namespace logging \
  --version 6.53.0 \
  -f logging/loki-values-scalable.yaml
```

Let's make sure `Loki` is up and running correctly.
In a terminal, let's port forward to `Loki` and keep it running:
```sh
kubectl port-forward -n logging svc/loki-gateway 3100:80
```
In another terminal we can now ask `Loki` what labels it currently has stored by calling:
```sh
curl -s -H "X-Scope-OrgID: anonymous" "http://localhost:3100/loki/api/v1/labels" | jq .
```
, which should return something like:
```sh
{
  "status": "success",
  "data": []
}
```
If `Loki` already received logs, the *data* field will contain some labels. The fact that we get a response is an indication that `Loki` works as expected.

But let's do further testing. Let's send a log manually by calling:
```sh
curl -i -X POST "http://localhost:3100/loki/api/v1/push" \
  -H "Content-Type: application/json" \
  -H "X-Scope-OrgID: anonymous" \
  --data-raw '{
    "streams": [
      {
        "stream": { "app": "manual-test" },
        "values": [
          ["'"$(date +%s%N)"'", "hallo from curl"]
        ]
      }
    ]
  }'
```
Let's now ask `Loki` about it:
```sh
curl -G -s -H "X-Scope-OrgID: anonymous" \
  "http://localhost:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={app="manual-test"}' \
  --data-urlencode "start=$(date -d '5 minutes ago' +%s%N)" \
  --data-urlencode "end=$(date +%s%N)" \
  --data-urlencode 'limit=20' | jq -r '.data.result[].values[] | .[1]'
```
, which will return:
```sh
hallo from curl
```
if everything works correctly. Note that you have to do this check within 5 minutes, as defined in the search query.

If all of this works, `Loki` is correctly set up. Basically, we are done, but let's add some bonus content, since we also would want to see how to push data to `Loki`.

## Alloy

To set up `Alloy`, let's find out what version are available:
```sh
helm search repo grafana/alloy --versions
```
, which will give us something like:
```sh
NAME                  	CHART VERSION	APP VERSION	DESCRIPTION
grafana/alloy         	1.6.0        	v1.13.0    	Grafana Alloy
grafana/alloy         	1.5.3        	v1.12.2    	Grafana Alloy
grafana/alloy         	1.5.2        	v1.12.2    	Grafana Alloy
grafana/alloy         	1.5.1        	v1.12.1    	Grafana Alloy
```

Before we install `Alloy` via `Helm`, let first create a custom configuration:
```yaml
alloy:
  configMap:
    create: true
    content: |-
      logging {
        level  = "info"
        format = "logfmt"
      }

      discovery.kubernetes "pods" {
        role = "pod"
      }

      discovery.relabel "pod_logs" {
        targets = discovery.kubernetes.pods.targets

        rule {
          source_labels = ["__meta_kubernetes_pod_label_app"]
          action        = "replace"
          target_label  = "app"
        }

        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          action        = "replace"
          target_label  = "namespace"
        }

        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          action        = "replace"
          target_label  = "pod"
        }

        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          action        = "replace"
          target_label  = "container"
        }
      }

      loki.source.kubernetes "pod_logs" {
        targets    = discovery.relabel.pod_logs.output
        forward_to = [loki.write.default.receiver]
      }

      loki.write "default" {
        endpoint {
          url = "http://loki-gateway.logging.svc.cluster.local/loki/api/v1/push"
          headers = {
            "X-Scope-OrgID" = "anonymous",
          }
        }
      }
```
, where we tell `Alloy` where to send the logs and add extra labels like *app*, *namespace* and others.
Now we can install `Alloy`:
```sh
helm install alloy grafana/alloy \
  --namespace logging \
  --version 1.6.0 \
  -f logging/alloy-values.yaml
```

Let's check if `Alloy` is successfully connecting to `Loki` by running:
```sh
kubectl logs -n logging -l app.kubernetes.io/name=alloy --tail=20 | grep -i loki
```
In the output we are looking for something like:
```sh
target=default/testapp-958dc567d-jmbhp:testapp component_id=loki.source.kubernetes.pod_logs
target=testapp/testapp-958dc567d-5fjkz:testapp component_id=loki.source.kubernetes.pod_logs
```
, which demonstrates the connection to `Loki` is working.

Now we can do some testing.
In a terminal, let's port forward to our testing application and keep it running:
```sh
kubectl port-forward -n testapp svc/testapp-service 8080:80
```
In another terminal we can generate some traffic by calling:
```sh
while true; do 
  curl -s http://localhost:8080
  echo "---"
  sleep 1
done
```
This should show something like:
```sh
Test App is Working!
---
Test App is Working!
---
Test App is Working!
---
Test App is Working!
---
Test App is Working!
```

`Loki` should now have more data to work with. Let's ask for the labels again:
```sh
curl -s -H "X-Scope-OrgID: anonymous" "http://localhost:3100/loki/api/v1/labels" | jq .
```
This should now return something like:
```sh
{
  "status": "success",
  "data": [
    "__stream_shard__",
    "app",
    "container",
    "instance",
    "job",
    "namespace",
    "pod",
    "service_name"
  ]
}
```
, where we now see `Loki` has labels to work with.

Let's now see what labels are available for our testing application:
```sh
curl -G -s -H "X-Scope-OrgID: anonymous" \
  "http://localhost:3100/loki/api/v1/series" \
  --data-urlencode 'match[]={app="testapp",namespace="testapp"}' \
  --data-urlencode 'limit=20' | jq .
```
, which should return something like:
```sh
{
  "status": "success",
  "data": [
    {
      "app": "testapp",
      "container": "testapp",
      "instance": "testapp/testapp-958dc567d-5fjkz:testapp",
      "job": "loki.source.kubernetes.pod_logs",
      "namespace": "testapp",
      "pod": "testapp-958dc567d-5fjkz",
      "service_name": "testapp"
    }
  ]
}
```
, where we notice labels for *namespace*, *app*, *pod*, and others.

Now let's retrieve actual logs for our application by running:
```sh
curl -G -s -H "X-Scope-OrgID: anonymous" \
  "http://localhost:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={app="testapp",namespace="testapp"}' \
  --data-urlencode 'limit=20' | jq -r '.data.result[].values[] | .[1]'
```
This should return something like:
```sh
2026/02/17 17:34:16 localhost:8080 127.0.0.1:40982 "GET / HTTP/1.1" 200 21 "curl/8.4.0" 3.708µs
2026/02/17 17:34:14 localhost:8080 127.0.0.1:45398 "GET / HTTP/1.1" 200 21 "curl/8.4.0" 8.208µs
```
, which looks good. Note that we will not see "Test App is Working!" because this is the response of a GET request. But the logs do show us that a GET request was made.

Now let's change the container of our testing application to actually log something:
```yaml
      containers:
      - name: testapp
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            while true; do
              echo "Test App is Working! rand=$((RANDOM % 10))"
              sleep 1
            done
```
Let's also reapply the application:
```sh
kubectl apply -f testapp
```
If we now call:
```sh
curl -G -s -H "X-Scope-OrgID: anonymous" \
  "http://localhost:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={app="testapp",namespace="testapp"}' \
  --data-urlencode 'limit=20' | jq -r '.data.result[].values[] | .[1]'
```
, we will see something like:
```sh
Test App is Working! rand=2
Test App is Working! rand=5
Test App is Working! rand=9
Test App is Working! rand=8
Test App is Working! rand=5
```
, which is exactly what we expect.

## Grafana

Let's also try to visualize some data in `grafana`.

To set up `Alloy`, let's find out what version are available:
```sh
helm search repo grafana/grafana --versions
```
, which will give us something like:
```sh
NAME                            	CHART VERSION	APP VERSION       	DESCRIPTION
grafana/grafana                 	10.5.15      	12.3.1            	The leading tool for querying and visualizing t...
grafana/grafana                 	10.5.14      	12.3.1            	The leading tool for querying and visualizing t...
grafana/grafana                 	10.5.13      	12.3.1            	The leading tool for querying and visualizing t...
grafana/grafana                 	10.5.12      	12.3.1            	The leading tool for querying and visualizing t...
```

Let's first create a custom configuration file:
```yaml
service:
  type: ClusterIP

persistence:
  enabled: true
  size: 5Gi

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        url: http://loki-gateway.logging.svc.cluster.local:80
        access: proxy
        isDefault: true
        jsonData:
          httpHeaderName1: X-Scope-OrgID
        secureJsonData:
          httpHeaderValue1: anonymous
```
Note we are adding a `Loki` datasource. This is the most important part.
Now wecan install `grafana`:
```sh
helm install grafana grafana/grafana \
  --namespace logging \
  --version 10.5.15 \
  -f logging/grafana-values.yaml
```

Before we access `grafana` UI, let's first get the admin password by running:
```sh
kubectl get secret -n logging grafana -o jsonpath="{.data.admin-password}" | base64 --decode
echo ""
```
, which should return something like:
```sh
oR8Wax33nvSBayCGrntwrWGqFhaCaHiQF6v0XYnd
```

Now we can port forward to `grafana`:
```sh
kubectl port-forward -n logging service/grafana 3000:80
```
In our browser we can navigate to *localhost:3000*. After we login, we can navigate to the *Explore* menu on the left. Make sure that `Loki` is selected as a data source. There are some filters from labels, where we can request *app* labels that match *testapp*. If we now execute this query, we will receive logs: 
```sh
2026-02-17 19:46:36	Test App is Working! rand=1
2026-02-17 19:46:37	Test App is Working! rand=4
2026-02-17 19:46:38	Test App is Working! rand=3
```
, which is exactly what we expect.

## Extra considerations

You probably noticed the usage of *anonymous* in `Alloy` and `grafana`. This is supposed to represent an organization id. So it should stay the same. If you want to configure more clusters and you want to know where the data is coming from, as per [grafana documentation](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/), it is a good practice to add cluster specific labels. This can be configured in `Alloy` like:
```yaml
rule {
  action       = "replace"
  target_label = "cluster"
  replacement  = "product1-dev-cluster"
}
```

## Cleanup

If you followed along, run the command to clean everything up:
```sh
helm uninstall loki --namespace logging
helm uninstall alloy --namespace logging
helm uninstall grafana --namespace logging
kubectl delete -f testapp
```
