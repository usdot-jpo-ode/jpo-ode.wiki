Starting with `schemaVersion=5`, all BSM metadata field contains a `receivedMessageDetails` element containing `locationData` and optionally `rxSource` (`rxMsg` log files only).  The `locationData` represents the location of the vehicle when this data record was logged and optionally the source of the data. Prior to `schemaVersion=5`, there was no `receiveMessageDetails` in BSM metadata.

For BSM records with `bsmSource=RV`, locationData will represent the location of the Ego Vehicle (EV) that received the BSM from a Remote Vehicle (RV) while the location data inside the BSM payload will represent the location of the RV. For BSMs inside a `rxMsg` log file, `rxSource` will be equal to `RV` as does `bsmSource`. For other log files that may contain BSM data (`bsmTx` and `bsmLogDuringEvent`), there `rxSource` will be `null` or not present in `receivedMessageDetails`.

For BSM records with `bsmSource=EV`, the `locationData` should be very close to or identical to the location data within the BSM payload.


