# Envoy on TOS

Envoy is an HTTP proxy for routing traffic between clients and services. This package starts the official v1.40.2 image on x86-64 and ARM64 as numeric UID and GID 101.

To check that the proxy is running, request `http://127.0.0.1:19520/healthz` from the NAS. The starter route responds directly on NAS loopback and has no configured upstream.

To proxy actual traffic, supply an Envoy bootstrap configuration for your listeners, routes and upstream clusters. Mount that configuration read-only in the container and replace the inline configuration argument with `--config-path /etc/envoy/envoy.yaml`. Keep the configuration readable by the selected UID and GID.

[Upstream configuration guide](https://www.envoyproxy.io/docs/envoy/v1.40.2/configuration/overview/overview) · [Privacy policy](PRIVACY.md)
