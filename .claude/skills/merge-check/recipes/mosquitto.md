# Mosquitto

The broker runs as a single StatefulSet replica. The `config` claim mounts at `/config` and contains the persistence database; the broker reads its configuration from a separate ConfigMap. Do not attach the production claim to a preflight Pod.

If GitHub has no release entry, read the version section of upstream's tagged `ChangeLog.txt`. For 2.0.23, [issue 3809](https://github.com/eclipse-mosquitto/mosquitto/issues/3809) reports silent loss after reconnect for MQTT 3.1.1 persistent sessions with exhausted incoming QoS 2 quota on both the old and new images. A passing TCP check, or even a publisher acknowledgment, does not establish subscriber delivery. Check whether deployed clients use that combination before treating a broker restart as a downtime-only risk.

This broker sets `connection_messages false`. An empty connection log does not rule out persistent sessions. Use client-side protocol, clean-session and publish QoS settings to establish exposure; a fresh broker Pod cannot reveal the existing sessions.
