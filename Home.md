# What is Conman? 
Conman is a tool to 
* mock RESTful endpoints
* dissect structure of HTTP requests
* simulate hung or malfunctioning endpoints (to test the elusive socket-timeout)  

# What can Conman serve as response? 
Conman can serve: 
* Any test based response (JSON, XML, HTML, TXT, etc) 
* Any binary content (images, pdf, mp3) 

# Quick start
1. Download the latest conman jar from here
2. Define the mappings in the configuration file
3. Execute the jar by issuing `java -jar conman.jar conman.yaml`
That's all, you have mocked your RESTful endpoints!
