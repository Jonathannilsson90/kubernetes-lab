# Kubernetes lab

## Introduction

Reasoning behind this project was to gain a basic understanding about Kubernetes locally with ALB.

## Installation and basic labs

- Followed this guide to get a basic understanding of installation and basic commands locally. [Basic kubernetes](https://kubernetes.io/docs/setup/learning-environment/)
- Kind to start a cluster locally [kind](https://kind.sigs.k8s.io/)

## Basic commands

- `kind create cluster`
- `kubctl apply -f deployment.yaml`
- `kubctl get node`
- `kubctl get pods`
- `kubctl get services`
- `kubectl get pods -o wide`  
  
## Get started with ALB

   ```bash
   kind create cluster --config=kind-config.yaml
   docker port kind-control-plane
   ```
