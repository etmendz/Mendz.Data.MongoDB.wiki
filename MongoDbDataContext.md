# MongoDbDataContext
Provides the database context for MongoDB.
## Constructors
Name | Description
---- | -----------
MongoDbDataContext() | Initializes a MongoDbDataContext.
## Properties
Name | Description
---- | -----------
IClientSessionHandle Session | Gets the client session handle.
## Inherited Properties
Name | Description
---- | -----------
IMongoDatabase Context | Gets the context instance.
## Methods
Name | Description
---- | -----------
BeginTransaction() | Begins a transaction.
EndTransaction() | Ends a transaction.
BeginTransactionAsync() | Begins a transaction asynchronously.
EndTransactionAsyn() | Ends a transaction asynchronously.

## Inherited Methods
Name | Description
---- | -----------
CreateContext() | Creates a context instance.
Dispose() | Disposes the MongoDbDataContext instance.