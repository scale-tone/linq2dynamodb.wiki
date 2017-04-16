A data context in your project will usually be designed as a child of [DataContext](https://github.com/scale-tone/linq2dynamodb/blob/master/Sources/Linq2DynamoDb.DataContext/DataContext.cs) with specific properties representing your tables:

```
public class ReviewsDataContext : DataContext
{
    private static readonly IAmazonDynamoDB DynamoDbClient;

    static ReviewsDataContext()
    {
        string accessKey, secretKey;
        GetAwsCredentials(out accessKey, out secretKey);
        DynamoDbClient = new AmazonDynamoDBClient(accessKey, secretKey);
    }

    public ReviewsDataContext() 
        : 
        base(DynamoDbClient, GetTableNamePrefixFromConfig())
    {
    }

    public DataTable<Movie> Movies { get { return this.GetTable<Movie>(); } }
    public DataTable<Review> Reviews { get { return this.GetTable<Review>(); } }
    // other tables...

}
```
