The import module consists of the below actions: 

1. Translate imported files into transaction domain objects
2. Perform tagging
3. Verify is the batch of transactions valid
4. Check existing transactions in collection: if virtual unresolved, upsert; if actual transaction left unhandled, delete.