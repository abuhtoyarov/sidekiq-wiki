Sidekiq is a cluster of worker processes "around" a Redis server. This page provides information on how to operate Sidekiq using Kubernetes.

## Basic Setup

Running and connecting to Redis...

## Safe Shutdown

How to configure k8s to get a clean shutdown with TSTP and TERM...

During the termination lifecycle, [k8s will send a SIGTERM to the root process on each pod](https://cloud.google.com/blog/products/containers-kubernetes/kubernetes-best-practices-terminating-with-grace):

> In practice, this means your application needs to handle the SIGTERM message and begin shutting down when it receives it. This means saving all data that needs to be saved, closing down network connections, finishing any work that is left, and other similar tasks.

[Sidekiq uses the TERM signal to start shutting down within the `timeout`/`-t` seconds](https://github.com/mperham/sidekiq/wiki/Signals#term).

k8s also has its own concept of a grace period, indicated by the [`terminationGracePeriodSeconds`](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/#hook-handler-execution) in the pod's configuration. k8s will wait this amount of time before sending a SIGKILL to the container, forcefully terminating all processes.

It's recommend to have the Sidekiq timeout set to a value **less than** the k8s `terminationGracePeriodSeconds`. If using the default Sidekiq timeout of 25 seconds, setting `terminationGracePeriodSeconds` in k8s to 30 seconds is recommended (the k8s default).

## Health Checks

How to get Kubernetes to verify Sidekiq process health...

## Autoscaling

Scaling via queue latency...

## Cloud Providers

Notes about using AWS, GCP, DO and other KaaS providers...?