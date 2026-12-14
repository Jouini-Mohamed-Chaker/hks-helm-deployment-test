# HKS Helm Demo

Minimal NGINX Helm chart for testing Helm application
provisioning through HPE Morpheus Kubernetes Service.

## Components

- NGINX Deployment
- Kubernetes ClusterIP Service
- One replica by default

## Requirements

- Kubernetes cluster
- Helm 3
- Access to Docker Hub

## Install

helm install hks-demo . --namespace helm-test --create-namespace

## Verify

kubectl get pods -n helm-test

kubectl get svc -n helm-test

## Upgrade

helm upgrade hks-demo . --namespace helm-test

## Uninstall

helm uninstall hks-demo --namespace helm-test