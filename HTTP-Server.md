#### Implement HTTP server methods
Implement five basic methods that an HTTP server can perform: GET, HEAD, DELETE, PUT, POST<br/>

Use CURL to issue a DELETE request:<br/>
curl -X "DELETE" http://localhost:1500/myfile.html<br/>
Implement it in the C function do_delete(File *stream, cconst char *uri, Properties *requestProperties, and Properties *responseHeaders) that is called by process_request().<br/>

Use CURL to issue a PUT request:<br/>
curl http://localhost:1500/serverfile.html --upload-file localfile.html<br/>
Implement it in the C method do_put(FILE *stream, const char* uri, Properties *requestHeaders, Properties *responseHeaders) that is called by process_request().<br/>

Use CURL to issue a POST request:<br/>
curl -d 'name=admin&shoesize=12' http://localhost:1500/formfile.html<br/>
Implement it in the C method do_post(FILE *stream, const char* uri, Properties *requestHeaders, Properties *responseHeaders) that is called by process_request().<br/>

#### Listing directories
do_get() determines whether the specified file is a directory. List the contents of a directory as a formatted HTML page. This method is an extension of GET and the server returns a 200 "OK" response. The content is sent as the body of the response, after the empty line that ends the request parameters. 


#### Improved MIME type processing
Match the type of a file and the appropriate MIME type, using HTTP servers flexible mechanisms and Apache Tika library. 

#### Threading
Add threading to the HTTP server. For each client request, dreate a separate thread to handle that request. The main() function calls process_request() with the client socket to process the request. 

Use a framework called a thread pool to queue tasks waiting for a thread from a fixed pool to become available. When one does, the thread pool selects a task waiting in the queue and assigns the free threed to run the task. When the task completes, the thread is reurned to the pool, ready to run another task