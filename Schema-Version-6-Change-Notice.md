
# Change Notes

The following changes are included in `schemaVersion=6` implementation:
1.	Traveler Information Message (TIM) broadcast requests are published into a new `topic.J2735TimBroadcastJson` (see [Sample topic.J2735TimBroadcastJson](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-topicj2735timbroadcastjson)). These messages comply with SAE J2735 2016 standard definition of TIM messages. The existing `topic.OdeTimBroadcastJson` (see [Sample topic.OdeTimBroadcastJson](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-topicodetimbroadcastjson)) still provides the TIM message broadcast request made by the Transportation Management Center (TMC), received, processed and broadcast by ODE to all designated recipients, i.e. Road Side Unit (RSU), and/or U.S. DOT Situation Data Warehouse (SDW). The schema of the metadata for the new topic is described in `docs/ODE_Output_Schema_Reference.docx` and the payload schema is specified by J2735 standard and consistent with Recevied TIM messages. In summary, new `request` data structure has been included in the output `metadata`. 
2.	`request` structure has also been added to `topic.OdeTimBroadcastPojo` and `topic.OdeTimBroadcastJson` metadata structure.
3.	`index` element has been removed from the `payload/data` structure. In its stead, `rsuIndex` element has been added to each RSU object in `metadata/request/rsus` array. It provides the same information as the prior `payload/data/index` element except that now there can be a unique index for each RSU.
4.	ODE timestamp format was modified to be fully compliant with ISO date/time format by eliminating the non-standard `[ZoneID]` component following the ISO timestamp.

*Note*: For [topic.J2735TimBroadcastJson](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-topicj2735timbroadcastjson) and [topic.OdeTimBroadcastJson](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice#sample-topicodetimbroadcastjson) messages (*NOT* TIM Broadcast REST API Request), there will always be an `rsus` object containing another `rsus` object *or* array. If the TIM message is broadcast to only one RSU, the inner `rsus` will be a JSON object. If the message is broadcast to multiple RSUs, the inner `rsus` will appear as a JSON array. See samples below.

# Sample Data
* [Sample TIM Broadcast REST API Request with MULTIPLE RSUs](https://github.com/usdot-jpo-ode/jpo-ode/wiki/files/Sample_TIM_Broadcast_REST_API_Request_with_MULTIPLE_RSUs.json)
* [Sample TIM Broadcast REST API Request with SINGLE RSU](https://github.com/usdot-jpo-ode/jpo-ode/wiki/files/Sample_TIM_Broadcast_REST_API_Request_with_SINGLE_RSU.json)
* [Sample topic.OdeTimBroadcastJson with MULTIPLE RSUs](https://github.com/usdot-jpo-ode/jpo-ode/wiki/files/Sample_topic.OdeTimBroadcastJson_with_MULTIPLE_RSUs.json)
* [Sample topic.OdeTimBroadcastJson with SINGLE RSU](https://github.com/usdot-jpo-ode/jpo-ode/wiki/files/Sample_topic.OdeTimBroadcastJson_with_SINGLE_RSU.json)
* [Sample topic.J2735TimBroadcastJson with MULTIPLE RSUs](https://github.com/usdot-jpo-ode/jpo-ode/wiki/files/Sample_topic.J2735TimBroadcastJson_with_MULTIPLE_RSUs.json)
* [Sample topic.J2735TimBroadcastJson with SINGLE RSU](https://github.com/usdot-jpo-ode/jpo-ode/wiki/files/Sample_topic.J2735TimBroadcastJson_with_SINGLE_RSU.json)



