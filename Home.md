
The first thing you need to do is to [define an entity, that will be stored in a DynamoDb table](Defining-Entities). 

Now, to access and modify the entities in DynamoDB you need to [create an instance of DataContext](Creating-DataContext-instances).

By now you can already [make queries](Making-queries) and [modifications](Creating,-Removing-and-Updating-entities).

But the more common way to use DataContext is to [derive your own child class from it](Deriving-from-DataContext).

Till now all your queries and updates are made directly against tables in DynamoDb. But the most exciting feature of LINQ2DynamoDB is in-memory caching, and [here is how to use it](Using-In-Memory-Cache). 

To simplify the deployment process, you may also use DataContext's [table creation methods](Creating-Tables).

Here you'll find a [short walkthrough](Walkthrough_-Switching-MvcMovie-sample-to-LINQ2DynamoDB), that demonstrates how to move the well-known ASP.Net MVC MvcMovie sample to LINQ2DynamoDB.DataContext.

You can also easily expose your [LINQ2DynamoDB.DataContext as an OData-endpoint](Exposing-LINQ2DynamoDB.DataContext-as-an-OData-endpoint).

And [a few words about versioning](LINQ2DynamoDB-Versions).

Core classes diagram:
![](Documentation_880763)

Caching classes diagram:
![](Documentation_880764)