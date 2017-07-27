This test demonstrates how to query an RSU for a list of set TIMs:
1. Create REST POST request containing JSON RSU information in the body
2. Submit request to `/tim/query`:

![TIM query example](images/query_tim.png)

3. Verify results:
- HTTP 200 `{"indicies_set",[5, 6]}` successful query with array of existing messages
- HTTP 408 `No response from RSU.` indicates a network error