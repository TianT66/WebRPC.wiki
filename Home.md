1. Build a stand-alone server: 
 1)You can build a stand-alone server by extracting the contents of the "WebServer.zip" file.
 2)Run the "WebServer" project.
 


2. Run the client program 1)
 Q:How to Invoke RPC Function On Server-Side.
 A:await WebClient.GetProxy<YourInterface>().Function(arg1,arg2);
