The ODE creates POJOs for supported J2735 messages that are decoded by the ASN1_Codec library. Supported message types include BSM, TIM, SPaT, MAP, SRM and SSM. These POJOs are serialized into JSON messages when they are put on Kafka JSON streams. Despite how the POJOs are based off the J2735 specification, they are not identical when serialized into JSON. This makes it less intuitive to implement them into schema registries and other technologies that can benefit from knowing the schema of these ODE JSON message types. Due to this, this wiki page intends to help with this effort by providing all of the JSON schemas for the supported message types. These schemas are valid for all data that comes from the "topic.Ode<message-type>Json" topics.

[BSM JSON Schema](BSM-JSON-Schema)

[TIM JSON Schema](TIM-JSON-Schema)

[SPaT JSON Schema](SPaT-JSON-Schema)

[MAP JSON Schema](MAP-JSON-Schema)

[SSM JSON Schema](SSM-JSON-Schema)

[SRM JSON Schema](SRM-JSON-Schema)