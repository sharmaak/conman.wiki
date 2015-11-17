## Conman Configuration
Conman uses YAML to define configuration. Configuration file has the following fields. For reference check [sample config file](https://raw.githubusercontent.com/sharmaak/conman/master/conf/conman.yaml)

### port
* This indicate the port on which Jetty will run, aka the application port. 

### mockServletUriMappings
* Servlet URI mapping for the mock servlet. Can have multiple mappings. 

### echoServletUriMappings
* Servlet URI mapping for the echo servlet. Can have multiple mappings. 
* The echo servlet is used for dissection of HTTP request (your request as seen by a server). 

### hungServletUriMappings
* Servlet URI mapping for the hung servlet. Can have multiple mappings. 
* A hung servlet simulates a malfunctioning or slow endpoint. Typically useful for testing socket-timeouts in web applications. 

### mockMappings
* This section is used to define mock endpoints and is used by mock-servlet. Can have multiple mock endpoint definitions. 
* A typical configuration looks like:  

```yaml
      # The URI of the RESTful endpoint
    - uri : /tests/100
      # HTTP method for this endpoint
      httpMethod : GET
      # content type of the response
      contentType : application/json
      # HTTP status code of the response 
      statusCode : 200
      # Body of the response. Notice that the actual data
      # should be typed after '|'. This ensures that you
      # can define any test here (JSON, XML, etc) and it 
      # shall be served verbatim as response body. 
      body : | 
             { 
               "name": "Amit Kumar Sharma" 
             }
```