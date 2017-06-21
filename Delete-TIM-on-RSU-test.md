To delete a TIM:

1. Create REST DELETE request containing JSON RSU information in the body
2. Submit the message to and add to-be-deleted TIM index in URL `/tim?index=5`
3. Verify success:
 - `{success:true, "variables": "[1.0.15628.4.1.4.1.11.3 = 6]"}` indicates the message was deleted
 - `{success:false, "error": "Inconsistent value"}` indicates there was no message at the specified index
 - `{success:false, "error": "Wrong value"}` indicates the index is out-of-bounds [0,99]