# Select
It get Apache Solr document with HTTP get or post request.
It support basic authorization as well
It works with Apache Solr are in cloud mode or not.

**Exmple without basic authorization**

    string jsonData
    SolrHTTPClient solr;
    solrBuildHttpParms parms = new solrBuildHttpParms();
    SolrHTTP.Config cfg = new Config();
    SolrJsonDocument docs;

    // Setup config without basic auth;
    cfg.solrServerUrl = "http://srv5.greatlord.com:8983";


    cfg.coreName = "techproducts";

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