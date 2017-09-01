## Goal

Import a roadside-unit log file containing BSMs and IEEE metadata/signature information and publish the messages to Kafka.

## Procedure

1. Build and run the ODE
2. Upload a file to the ODE using either the web UI at `localhost:8080` or by dropping a log file in the ODE's `uploads/bsmlog` directory.
3. Verify the messages are properly decoded by checking the message metadata on the web UI. For example, the generatedAt field should match the expected date (i.e. when the file was created). You may use the data files available at https://github.com/usdot-jpo-ode/jpo-ode data/bsmLogDuringEvent.bin and https://github.com/usdot-jpo-ode/jpo-ode data/bsmTx.bin.