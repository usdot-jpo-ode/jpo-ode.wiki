This test demonstrates how to query an RSU for a list of set TIMs:
1. Create REST POST request containing JSON RSU information in the body
2. Submit request to `/tim/query`:

![TIM query example](images/query_tim.png)

3. Verify results:
- `{"success":"true", "indicies_set":[4, 5]}` successful query with array of existing messages
- `{"success":"false", "error": "Timeout"}` indicates a network error