The core idea of attachment is for saving related documents to a transaction.  For example, a payment for salary tax is attached with a tax invoice.  

Since attachment is related to transaction, every modification for attachment must related to transaction entity.  To simplify use case, there is only create and delete endpoint - no update or versioning for attachments.

The 2 basic non-readonly scenarios are below: 

- add attachment (save attachment and update corresponding transaction to link with the attachment)
- delete attachment (delete attachment and remove linkage with attachment)

Technology stackwise, it is using MongoDB GridFS.  

