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

# REST and RESTful

Representational State Transfer; set of design principles used for designing how software applications communicate over the internet; An API that follows these rules/principles is called a RESTful API

principles:
1) client-server separation: client handles UI, sv handles business logic and data and both communicate using http
2) statelessness: every req from the client must contain all the information the server needs to understand and process it; the server does not store any memory of past requests or client sessions
3) uniform interface: is the core constraint that separates REST from other network architectures; includes 4 concepts: resource identification thru URIs(URIs should name the resource itself, not the action you want to take on it. For example, use /orders/105 instead of /getOrder?id=105), resource manipulation thru representation(Clients never interact directly with the server's database. Instead, when a client requests a resource, the server sends back a representation of its current state—usually formatted as JSON or XML. if client wants to update or delete a resource, it modifies that representation (e.g., changing "status": "pending" to "status": "shipped" in a JSON object) and sends it back to the server along with metadata and the appropriate HTTP method), self-descriptive messages(Every message (both the client's request and the server's response) must contain enough information to describe how to process it, without needing outside context or prior messages. Messages use standard HTTP methods (GET, POST, DELETE) to clearly state the intent, HTTP status codes (200 OK, 404 Not Found) to report the outcome, and headers like Content-Type: application/json to tell the receiver how to parse the body. any intermediary like cache or proxy can understand the whats happening by inspecting a single msg), hypermedia as engine of application state(server guides the client on what actions are available next by embedding clickable links directly inside the response data. eg. upon checking bank a/c json res includes links for deposit and withdrawal. these can be accessed by frontend using fetch), 
4) layered system(client doesn't need to know whether it's communicating directly with the application server or through intermediate layers),
5) cacheability: requires server responses to explicitly label themselves as cacheable or non-cacheable and specify how long they stay fresh so clients or intermediaries can reuse stored data instead of hitting the server again
6) code-on-demand --optional constraint (it states that server can optionally send executable code to the client. eg. can send a js to validate user input b4 frontend checks its hardcoded rules); 

diff b/w restful and rest api: RESTful API strictly adheres to every architectural constraint of REST, while a REST API is any web service loosely modeled on those principles