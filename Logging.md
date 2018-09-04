**Note: This solution is being reviewed to use ElasticSearch Stack and will be updated in due course.**

***

A common logging approach is taken across all services to allow for consistent readability and ease of log correlation in future.

All log entries are key value pairs in a CSV (Comma Separated Value) format.

All log entries will contain:
* `timestamp` - Timestamp of the entry in format `%Y/%m/%d %H.%M.%S.%f`
* `service_id` - Service ID (e.g. lounge_tv, webserver, etc.)
* `service_type` - Service type for the application (e.g. tv_lg_netcast, nest, webserver)
* `category` - One of three values depending on why the log entry is being made: INBOUND, INTERNAL or OUTBOUND
* `result` - One of three values depending on the outcome of the operation being performed: PASS, FAIL, EXCEPTION
* `description` - Additional information/description of log entry. If none provided, default value is "-"
* `exception` - [optional] Only required for entries with a category value of EXCEPTION. Details of the exception that has been encountered.

Following the above, different values will follow depending on the log category:

### Inbound
These entries relate to requests coming into the service.

* `client_ip` - IP address of the client that made the request
* `client_user` - Username of client that made the request (default value is "-" if unknown)
* `server_ip` - IP address that the client used to make the request
* `server_thread_port` - Port number within the threads in the Python service that is 'responding' to the request (this will assist monitoring of load balancing)
* `server_method` - HTTP request method (e.g. GET, PUT, POST, etc.)
* `server_request_uri` - Resource that the client requested
* `server_request_query` - Query string from url (default value is "-" if none present)
* `server_request_body` - Request payload/body (default value is "-" if none present)
* `http_response_code` - HTTP response code returned to the client (e.g. 200, 420, 500)

Pattern for non-error INBOUND log entry:

_timestamp={timestamp}, service_id={service_id}, service_type={service_type}, category=INBOUND, result={result}, client_ip={client_ip}, client_user={client_user}, server_ip={server_ip}, server_thread_port={server_thread_port}, server_method={server_method}, server_request_uri={server_request_uri}, server_request_query={server_request_query}, server_request_body={server_request_body}, http_response_code={http_response_code}, description={description}_

### Internal
These entries relate to operations and functions carried out within the service.

* `operation` - Operation or function being carried out by the service

Pattern for non-error INTERNAL log entry:

_timestamp={timestamp}, service_id={service_id}, service_type={service_type}, category=INTERNAL, result={result}, operation={operation}, description={description}_

### Outbound
These entries relate to interactions initiated by the service externally (e.g. to a device or web API).

* `service_ip` - Hostname/IP address of API that a request has been made to
* `service_port` - API resource that has been called
* `service_method` - HTTP request method (e.g. GET, PUT, POST, etc.)
* `service_request_uri` - API resource that has been called
* `service_request_query` - Query string included in url for the request made (default value is "-" if none present)
* `service_request_body` - Payload/body included in the request (default value is "-" if none present)
* `http_response_code` - HTTP response code returned by the API (e.g. 200, 420, 500)

Pattern for non-error OUTBOUND log entry:

_timestamp={timestamp}, service_id={service_id}, service_type={service_type}, category=OUTBOUND, result={result}, service_ip={service_ip}, service_port={service_port}, service_method={service_method}, service_request_uri={service_request_uri}, service_request_query={service_request_query}, service_request_body={service_request_body}, http_response_code={http_response_code}, description={description}_