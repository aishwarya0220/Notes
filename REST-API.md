# Pagination

used in apis to divide a large dataset into smaller chunks (pages) instead of returning all records in a single API response; w/o pagination, if db has 1 million data, in a single req it might need to return all data leading to latency, poor user exp(user doesnt need all at once), memory consumption thus we use pagination; 

- types
1) offset based pagination: relies on query parameters(GET /api/products?limit=10&offset=10); slows down for large datasets as need to scan and skip many rows. eg.offset=10000, records can shift b/w pages when new records are inserted/deleted
2) cursor based pagination: instead of specifying the records to skip, we specify a cursor of where to continue. initial req may look like GET /api/products?limit=3 with res: { "data": [ {"id": 101}, {"id": 102}, {"id": 103} ], "nextCursor": 103 }, next api call becomes GET /api/products?limit=3&cursor=103(where id > 103, limit 3) which responds next 3; gr8 for inf scroll; issues: jumping directly to page 50 is difficult; keyset pagination: is a db querying techq used to implement cursor based pagination; 

app.get('/api/users', async (req, res) => {
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 10;

    const offset = (page - 1) * limit;

    const users = await db.query(
        `SELECT * FROM users
         ORDER BY id
         LIMIT $1 OFFSET $2`,
        [limit, offset]
    );

    res.json({
        page: page,
        limit: limit,
        data: users.rows
    });
});

is pagination implemented at HTTP level or database level? it is an API design concept exposed through HTTP query parameters, but its implementation generally involves backend application logic and database queries; a good paginated api res must provide metadata along with actual records.

eg. 
{
  "data": [
    {"id": 6, "name": "John"},
    {"id": 7, "name": "Alex"},
    {"id": 8, "name": "Sam"}
  ],
  "pagination": {
    "currentPage": 2,
    "pageSize": 3,
    "totalRecords": 20,
    "totalPages": 7,
    "hasNextPage": true,
    "hasPreviousPage": true
  }
}

