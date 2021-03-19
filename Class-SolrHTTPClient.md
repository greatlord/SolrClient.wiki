# class SolrHTTPClient

This class contain main commucations layer betwin dotnet and solr 
It is writen be lightwieght and you do not need have zookepper client or server setup

Follow main interface exists 

**method**
* Select()
  - calling on solr url http://localhost:8393/solr/corename/select

* SelectAsync()
  - calling on solr url http://localhost:8393/solr/corename/select

* Schema()
  - calling on solr url http://localhost:8393/solr/corename/schema

* SchemaAsync()
  - calling on solr url http://localhost:8393/solr/corename/schema

* SchemaFields()
  - calling on solr url http://localhost:8393/solr/corename/schema/fields

* SchemaFieldsAsync()
  - calling on solr url http://localhost:8393/solr/corename/schema/fields



Select
SelectAsync
They calling on solr http/https api collection/select and support everything solr support no limit at all,
it change from Get to Post when it need it, if postdata is null it will be using Get method instead for post.

## Select Example

    string jsonData
    SolrHTTPClient solr;
    solrBuildHttpParms parms = new solrBuildHttpParms();
    SolrHTTP.Config cfg = new Config();
    SolrJsonDocument docs;

    // Setup config without basic auth;
    cfg.solrServerUrl = "http://srv5.greatlord.com:8983";
    cfg.solrCore = new SolrHTTP.CoreConfig[1];
    cfg.solrCore[0] = new CoreConfig();

    cfg.solrCore[0].coreName = "techproducts";

    // create solr http client
    solr = new SolrHTTPClient(cfg);

    // add parms you want for select
    parms.Add("q","*:*");
    parms.Add("start","0");
    parms.Add("rows","1");

    // execute the client with http Get method
    jsonData = solr.Select(0,parms,null);

    if ( solr.status.StatusCode != System.Net.HttpStatusCode.OK ) {
         // fail getinng any data from solr server
         return true;
    }

    // transform the data to a solr document
    docs = JsonSerializer.Deserialize<SolrJsonDocument>( jsonData );
    
    // You need transform the data to you own model it is store as json document at response.docs field
    // example 
    
    MyObjectModel obj = JsonSerializer.Deserialize<MyObjectModel>( docs.response.docs );
    
    ....