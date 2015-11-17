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
1. Download and unzip the latest conman zip file from [here](https://github.com/sharmaak/conman/releases/latest)
1. Unzip will create a folder called conman. The folder will have two files: conman.jar and conman.yaml. 
1. Update the configuration in conman.yaml to suite your needs. 
3. Execute the jar by issuing `java -jar conman.jar conman.yaml`
That's all, you have mocked your RESTful endpoints!

For detailed configuration refer to the [configuration page](https://github.com/sharmaak/conman/wiki/Configuration) in this wiki. 