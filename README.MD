lsblk
lsblk -f
df -h

"""For Ubuntu Linux """

sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
sudo mkdir -p /data/docker
sudo systemctl stop docker
sudo nano /etc/docker/daemon.json


# Add json
{
  "data-root": "/data/docker"
}

# if we get cannot open the file use below

sudo mkdir -p /etc/docker
sudo nano /etc/docker/daemon.json

{
  "data-root": "/data/docker"
}

and Save: Ctrl + O → Enter → Ctrl + X

sudo systemctl restart docker
docker info | grep "Docker Root Dir"

# Install docker
sudo apt-get remove -y docker.io docker-doc docker-compose podman-docker containerd runc

sudo apt-get update
sudo apt-get install -y ca-certificates curl


sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null


sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable docker
sudo systemctl start docker

sudo usermod -aG docker ubuntu

# Later install kubectl and eksctl 
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.34.2/2025-11-13/bin/linux/amd64/kubectl
chmod +x ./kubectl
mkdir -p $HOME/bin && cp ./kubectl  /usr/local/bin && export PATH=$HOME/bin:$PATH

ARCH=amd64
PLATFORM=$(uname -s)_$ARCH
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl

# do 
aws configure 


# eks addons -  vpc-cni kube-proxy coredns


# Create ECR repository for frontend and backend

aws sts get-caller-identity

aws ecr create-repository \
  --repository-name monitoring-frontend \
  --region ap-southeast-2

aws ecr create-repository \
  --repository-name monitoring-backend \
  --region ap-southeast-2


# go to backend 
docker build -t monitoring-backend:v1 . 
or
cd backend

docker build --platform linux/amd64 \
  -t monitoring-backend:v1 .

docker tag monitoring-backend:v1 \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/monitoring-backend:v1

docker push \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/monitoring-backend:v1


# for frontend

cd ../frontend

docker build --platform linux/amd64 \
  -t monitoring-frontend:v1 .

docker tag monitoring-frontend:v1 \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/monitoring-frontend:v1

docker push \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/monitoring-frontend:v1

# Login to ecr and push the images to ecr
aws ecr get-login-password --region $AWS_REGION | \
docker login \
  --username AWS \
  --password-stdin \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com


# Verify ECR images
aws ecr list-images \
  --repository-name monitoring-frontend \
  --region ap-southeast-2

aws ecr list-images \
  --repository-name monitoring-backend \
  --region ap-southeast-2


kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml

# Access your frontend application
# Because we are using ClusterIP, access it through port-forwarding.
kubectl port-forward \
  svc/frontend 8080:80 \
  -n my-app

 

# Update the existing nodegroup:
  eksctl upgrade nodegroup \
  --config-file eks-ctl.yaml \
  --approve


# Increase worker nodes to 3
eksctl scale nodegroup \
  --cluster monitoring-dev \
  --name monitoring-nodes \
  --nodes 3 \
  --region ap-southeast-2   

#   if any error above , use below 

aws eks update-nodegroup-config \
  --cluster-name monitoring-dev \
  --nodegroup-name monitoring-nodes \
  --scaling-config minSize=2,maxSize=3,desiredSize=3 \
  --region ap-southeast-2


  # Get LoadBalancer IP
  kubectl get svc frontend -n my-app -w

  http://frontend-load-balancer-dns


  # Installing helm
  # Run these commands from the machine where you manage your EKS cluster:
  kubectl get nodes
kubectl get pods -n my-app
helm version

# If helm is not installed Install it 
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version

kubectl get storageclass

kubectl create namespace monitoring
kubectl get namespaces

# Install Prometheus and Grafana
# First, add the Prometheus community Helm repository:

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update
# Now install the complete monitoring stack:
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.service.type=ClusterIP \
  --set prometheus.prometheusSpec.retention=7d

This installation includes:
Component	Purpose
Prometheus	Collects and stores metrics
Grafana	Displays monitoring dashboards
Alertmanager	Handles alerts
Node Exporter	Collects Linux node metrics
kube-state-metrics	Monitors Kubernetes resource states
Prometheus Operator	Manages Prometheus configurations


kubectl get pods -n monitoring
kubectl get svc -n monitoring

You should find services similar to:
- monitoring-grafana
- monitoring-kube-prometheus-prometheus
- monitoring-kube-prometheus-alertmanager


Access Grafana
=================
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring

Grafana: http://localhost:3000 
if above not work 
ssh -i ".\testing-key" -L 3000:localhost:3000 ubuntu@3.25.77.124

Username: admin
Password: prom-operator

get password of grafana
======================
kubectl get secret monitoring-grafana \
-n monitoring \
-o jsonpath="{.data.admin-password}" | base64 -d


Access Prometheus
=================
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring

ssh -i "your-key.pem" -L 9090:localhost:9090 ubuntu@YOUR_EC2_PUBLIC_IP

Prometheus: http://localhost:9090



If the Alertmanager pod is running, access its UI using port-forward:

Access AlertManager
===================

kubectl port-forward \
  svc/monitoring-kube-prometheus-alertmanager \
  9093:9093 -n monitoring


ssh -i "your-key.pem" -L 9093:localhost:9093 ubuntu@YOUR_EC2_PUBLIC_IP

Prometheus: http://localhost:9093
You should see the Alertmanager interface. It includes sections such as Alerts, Silences and Status.

Exporters expose metrics from Kubernetes, nodes, containers and applications.
Prometheus collects those metrics.
Prometheus alerting rules evaluate conditions, such as CPU usage above 80%.
When a condition remains true for the configured duration, Prometheus fires an alert.
Alertmanager receives the alert, groups and deduplicates it, applies routing and sends notifications.
You receive the notification through configured receivers such as Slack, email or PagerDuty.

verify Alertmanager is running

kubectl get pods -n monitoring  

we can see 
alertmanager-monitoring-kube-prometheus-alertmanager-0

Check the Alertmanager service:
kubectl get svc -n monitoring

monitoring-kube-prometheus-alertmanager

Check the Alertmanager custom resource:
kubectl get alertmanager -n monitoring



Understand Prometheus alerting rules
An alert rule defines when Prometheus should generate an alert.

For example:
- CPU usage exceeds 80%.
- A pod restarts repeatedly.
- An application endpoint becomes unavailable.
- Memory usage exceeds 90%.
With kube-prometheus-stack, you can define these rules using a Kubernetes custom resource called PrometheusRule. The Prometheus Operator discovers the resource and configures Prometheus to evaluate its rules.


helm list -n monitoring
Also check which labels your Prometheus instance uses to select alert rules:

kubectl get prometheus -n monitoring -o yaml

we can see 
release: monitoring

Look under spec.ruleSelector. The label we add to our rule must match that selector. With the common default Helm configuration, it is:


Create your first test alert
======================
vi test-alert.yaml

Add this configuration. Replace monitoring in the release label if your Helm release uses a different name.

we need to add below code

apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: test-alert-rules
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: test-alert-group
      rules:
        - alert: TestAlert
          expr: vector(1)
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "This is my first test alert"
            description: "Testing Prometheus and Alertmanager integration."


kubectl apply -f test-alert.yaml

kubectl get prometheusrule -n monitoring

What does this rule mean?
Configuration	Meaning
alert: TestAlert	Name of the alert
expr: vector(1)	Expression that always returns a value
for: 1m	Condition must remain true for one minute
severity: warning	Alert severity label
summary	Short alert description
description	Detailed alert explanation

Because vector(1) always returns 1, Prometheus should move this alert from Pending to Firing after one minute, provided the rule is discovered and evaluated.


*** we can check the alert in prometheus  in alerts page and also in alert manager page 

mportant: Alert received does not mean notification sent
There are two separate things:
1. Prometheus generates and sends the alert.
2. Alertmanager decides where to send a notification.
To receive notifications, you must configure a receiver, such as Slack or email.

the above alert is testing alert 
Clean up your test alert
kubectl delete -f test-alert.yaml


real Kubernetes alert
==========

vim node-alert-rules.yaml

Add this rule to another PrometheusRule file:

Cpu and memory usage alert 
===========


apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: node-resource-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: node-resource-alerts
      rules:

        # Node CPU usage above 80%
        - alert: NodeCPUUsageHigh
          expr: |
            (
              100 * (
                1 - avg by (instance) (
                  rate(node_cpu_seconds_total{mode="idle"}[5m])
                )
              )
            ) > 80
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage on node {{ $labels.instance }}"
            description: "Node CPU usage is above 80% for more than 5 minutes. Current value: {{ $value | printf \"%.2f\" }}%"

        # Node memory usage above 90%
        - alert: NodeMemoryUsageHigh
          expr: |
            (
              100 * (
                1 -
                node_memory_MemAvailable_bytes
                /
                node_memory_MemTotal_bytes
              )
            ) > 90
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High memory usage on node {{ $labels.instance }}"
            description: "Node memory usage is above 90% for more than 5 minutes. Current value: {{ $value | printf \"%.2f\" }}%"


kubectl apply -f node-alert-rules.yaml

kubectl get prometheusrule -n monitoring


========
Sending alerts to Slack 
============

We'll use a Slack Incoming Webhook and Kubernetes Secret so that your webhook URL is not exposed in the Helm configuration.

Create a Slack Incoming Webhook
1. Open the Slack API Apps page.
2. Click Create New App.
3. Select From scratch.
4. Give your app a name, such as EKS Alertmanager.
5. Select your Slack workspace.
6. Open Incoming Webhooks and enable it.
7. Click Add New Webhook to Workspace.
8. Select the channel where you want alerts, for example #devops-alerts.
9. Authorize the app.
10. Copy the generated webhook URL.

https://hooks.slack.com/services/XXXXXXXXX/XXXXXXXXX/XXXXXXXXXXXXXXXX

Do not share it in chat, GitHub, or your YAML files. Anyone with this URL may be able to post messages to your Slack channel.
2. Store the webhook URL in a Kubernetes Secret
Create a temporary file on your terminal:

vi slack-webhook-url.txt

Paste your actual webhook URL into the file and save it.

Create the Kubernetes Secret:
kubectl create secret generic slack-webhook \
  --from-file=url=slack-webhook-url.txt \
  -n monitoring

kubectl get secret slack-webhook -n monitoring

rm -f slack-webhook-url.txt

The secret will be mounted into the Alertmanager pod by the Helm configuration.
3. Find your Helm release name
Run:

helm list -n monitoring

Before changing Helm values, back up your existing configuration:
helm get values monitoring -n monitoring -o yaml > current-values.yaml

Configure Alertmanager to send Slack notifications
Create a new file:

vi alertmanager-slack-values.yaml


alertmanager:
  enabled: true

  alertmanagerSpec:
    secrets:
      - slack-webhook

  config:
    global:
      resolve_timeout: 5m

    route:
      receiver: "null"
      group_by:
        - alertname
        - instance
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h

      routes:
        - receiver: "slack"
          matchers:
            - alertname=~"NodeCPUUsageHigh|NodeMemoryUsageHigh"

    receivers:
      - name: "null"

      - name: "slack"
        slack_configs:
          - api_url_file: /etc/alertmanager/secrets/slack-webhook/url
            send_resolved: true
            title: '{{ .CommonLabels.alertname }}'
            text: |-
              {{ range .Alerts }}
              *Alert:* {{ .Labels.alertname }}
              *Severity:* {{ .Labels.severity }}
              *Node:* {{ .Labels.instance }}
              *Summary:* {{ .Annotations.summary }}
              *Description:* {{ .Annotations.description }}
              *Status:* {{ .Status }}
              {{ end }}



Upgrade your Helm release
Important: Helm upgrades should retain your existing custom values. Combine your existing current-values.yaml with the new Alertmanager settings in a single values file. Do not replace your existing configuration accidentally.

For example, if you have saved your combined configuration as monitoring-values.yaml, run:
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f monitoring-values.yaml


Wait for the Alertmanager pod to become ready:
  kubectl get pods -n monitoring -w

Check the Alertmanager configuration:

kubectl get secret slack-webhook -n monitoring
kubectl get pods -n monitoring


Important troubleshooting
If you don't receive notifications:

kubectl get secret slack-webhook -n monitoring
kubectl get pods -n monitoring
kubectl get prometheusrule -n monitoring


Check these common problems:
- The webhook URL is incorrect or revoked.
- The secret isn't mounted into Alertmanager.
- The Helm release name or chart values are incorrect.
- The Prometheus alert rule isn't firing.
- The alert name doesn't match the configured route.
- Alertmanager has a configuration error.
One important point: Your current CPU and memory rules only fire when their thresholds are exceeded for five minutes. Therefore, not receiving a Slack message while node usage is normal is expected.








apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kubernetes-alert-rules
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: kubernetes-pod-alerts
      rules:
        - alert: KubernetesPodRestarting
          expr: |
            increase(kube_pod_container_status_restarts_total[5m]) > 2
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "Container restarting repeatedly"
            description: "A container has restarted more than twice in the last five minutes."


kubectl apply -f kubernetes-alerts.yaml

This alert fires when a container has more than two restarts in five minutes and that condition persists for one minute.





# --------------
Execute these PromQL queries
===========================

kubectl get nodes 

kubectl run cpu-stress-node \
  --image=polinux/stress-ng \
  --restart=Never \
  --overrides='{"spec": {"nodeName": "<YOUR-NODE-NAME>"}}' \
  -- --cpu 0 --timeout 120s

kubectl top nodes
kubectl delete pod cpu-stress-node


1.Check all monitoring targets

up

2.CPU utilization by Kubernetes node

100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))


3.Memory utilization by node

100 * (1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)

4.CPU usage by pod

sum by (namespace, pod) (
  rate(container_cpu_usage_seconds_total{
    container!="",
    image!=""
  }[5m])
)

5.Memory usage by pod

sum by (namespace, pod) (
  container_memory_working_set_bytes{
    container!="",
    image!=""
  }
)


6.Pod restart counts

sum by (namespace, pod) (
  kube_pod_container_status_restarts_total
)

7.Number of running pods by namespace

count by (namespace) (
  kube_pod_status_phase{phase="Running"} == 1
)

8.Requests per second (RPS): Shows the current traffic rate averaged over 5 minutes.

sum(rate(apiserver_request_total[5m]))

9.Total requests in the last hour: Shows the exact count of requests over a specific time window.

sum(increase(apiserver_request_total[1h]))

10.Filter by HTTP status code or verb: Break down requests by success/error codes (200, 404, 500) or Kubernetes verbs (GET, POST, WATCH).

sum by (code, verb) (rate(apiserver_request_total[5m]))
sum by (200, POST) (rate(apiserver_request_total[5m]))



Check Your Own Application's API Requests
sum by (POST, 200, path) (rate(http_requests_total[5m]))
sum by (POST, 200) (rate(http_requests_total[5m]))



========= Phase 3 is completed

Phase 4 – Cluster and infrastructure monitoring

Configure and understand:
- Node CPU utilization.
- Node memory utilization.
- Node disk utilization.
- Pod CPU consumption.
- Pod memory consumption.
- Pod restart count.
- Pod status.
- Deployment availability.
- Kubernetes resource utilization.



Phase 5 – Application and API monitoring
- Backend application metrics.
- HTTP request count.
- API response time.
- HTTP 4xx and 5xx errors.
- Request throughput.
- Database metrics if we add a database later.
- Service and Ingress metrics.

Phase 6 – Grafana dashboards and alerts

Create dashboards for:
- EKS cluster overview.
- Node monitoring.
- Pod monitoring.
- Application monitoring.
- API performance.
Configure alerts for high CPU, high memory, pod restarts and API failures.



Phase 7 – Monitoring experiments

Intentionally create problems:
- Increase CPU usage.
- Consume excessive memory.
- Kill a pod.
- Stop a deployment.
- Generate 500 API errors.
- Generate high API traffic.
Observe how Prometheus detects the problems and how Grafana displays them.

. Important: What Prometheus components actually monitor
I want you to understand these components rather than simply installing Helm charts.
Component	What it monitors
Prometheus Server	Scrapes and stores metrics
Node Exporter	Linux EC2 worker-node metrics
kube-state-metrics	Kubernetes object states
Kubelet / cAdvisor	Container resource usage
Prometheus Operator	Manages Prometheus configuration
Alertmanager	Routes and manages alerts
Grafana	Dashboards and visualization