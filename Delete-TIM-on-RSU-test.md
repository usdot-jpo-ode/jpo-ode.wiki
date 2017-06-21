To delete a TIM:

1. Create REST DELETE request containing JSON RSU information in the body

![Delete TIM screenshot](images/delete_tim.png)

2. Submit the message to and add to-be-deleted TIM index in URL `/tim?index=5`
3. Verify success:
 - `{success:true, "variables": "[1.0.15628.4.1.4.1.11.3 = 6]"}` indicates the message was successfully deleted
 - `{success:false, "error": "No message at index X"}` indicates there was no message to delete
 - `{success:false, "error": "Invalid index -1"}` indicates the index is out-of-bounds [0,99]
 - `{success:false, "error": "Timeout"}` indicates a network error