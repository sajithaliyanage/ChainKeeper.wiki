ChainKeeper contains multiple endpoints to retrieve data from blockchain. It contains end points for
* Block Data
* Transaction Data
* Input Data
* Output Data

**Block Data**
1. Get basic block data - `curl -X GET "http://DOMAIN/blocksci/api/v5/block/<int:block_height>"`
2. Get block range - `curl -X GET "http://DOMAIN/blocksci/api/v5/block/<int:block_height>/<int:block_height>`

**Tx Data**
1. Get basic Tx data with hash - `curl -X GET "http://DOMAIN/blocksci/api/v5/tx_with_hash/<string:tx_hash>`
2. Get basic Tx data with index - `curl -X GET "http://DOMAIN/blocksci/api/v5/tx_with_hash/<int:tx_index>`

**Input Data**
1. Get basic Input data with hash - `curl -X GET "http://DOMAIN/blocksci/api/v5/tx_inputs/<string:tx_hash>`
2. Get basic Input data with index - `curl -X GET "http://DOMAIN/blocksci/api/v5/tx_inputs/<int:tx_index>` 

**Output Data**
1. Get basic Output data with hash - `curl -X GET "http://DOMAIN/blocksci/api/v5/tx_outputs/<string:tx_hash>`
2. Get basic Output data with index - `curl -X GET "http://DOMAIN/blocksci/api/v5/tx_outputs/<int:tx_index>` 

REST API development is based on Python Flask integrated with BlockSci python library. 
Many more coming soon!... 