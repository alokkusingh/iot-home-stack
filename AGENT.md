# Agent Guide

## Scope
- This repository documents the IoT Home Stack: Mosquitto MQTT configuration, device topics, payloads, and access-control rules.
- Coordinate contract changes with the ESP32 firmware in `iot-device` and the consumer/producer behavior in `iot-telemetry-service`.

## Working safely
- Preserve least-privilege MQTT ACLs and certificate-based client authentication; do not broaden topic access to make a local test pass.
- Treat the `secret/` directory and all certificate/key material as sensitive. Do not print, copy, or commit private keys, passwords, or real credentials.
- Keep topic and payload examples consistent across this repository and the service documentation.

## Validation
- This repository has no application build or automated test suite. Review configuration syntax and MQTT topic/ACL consistency; do not apply changes to a live broker without explicit authorization.