A common logging approach is taken across all services to allow for consistent readability and ease of log correlation in future.

All log entries are delimited by a double colon symbol - `::`

All log entries will contain:
* `timestamp` - Timestamp of the entry in format `%Y/%m/%d %H.%M.%S.%f`
* `serviceid` - Service ID (e.g. lounge_tv, webserver, etc.)
* `servicetype` - Service type for the application (e.g. tv_lg_netcast, nest, webserver)
* `logcategory` - One of three values depending on why the log entry is being made: INBOUND, INTERNAL or OUTBOUND
* `result` - One of three values depending on the outcome of the operation being performed: PASS, FAIL, EXCEPTION

Following the above, different values will follow depending on the log category:

### Inbound
These entries relate to requests coming into the service.

* `ip` - IP address of client that made the request
* `uri` - Resource that the client requested
* `method` - HTTP request method (e.g. GET, PUT, POST, etc.)
* `httpresponse` - HTTP response code returned to the client (e.g. 200, 420, 500)
* `desc` - [optional] Additional information, such as query string of request

Pattern for non-error INBOUND log entry:

`INFO:root::{timestamp}::{serviceid}::{servicetype}::INBOUND::{result}::{ip}::{uri}::{method}::{httpresponse}::{desc}`

### Internal
These entries relate to operations and functions carried out within the service.

* `operation` - Operation or function being carried out by the service
* `desc` - [optional] Additional information, such as state of operation being run

Pattern for non-error INTERNAL log entry:

`INFO:root::{timestamp}::{serviceid}::{servicetype}::INTERNAL::{result}::{operation}::{desc}`

### Outbound
These entries relate to interactions initiated by the service externally (e.g. to a device or web API).

* `ip` - URL/IP address of API that a request has been made to
* `uri` - API resource that has been called
* `method` - HTTP request method (e.g. GET, PUT, POST, etc.)
* `httpresponse` - HTTP response code returned by the API (e.g. 200, 420, 500)
* `desc` - [optional] Additional information, such as query string of request

Pattern for non-error OUTBOUND log entry:

`INFO:root::{timestamp}::{serviceid}::{servicetype}::OUTBOUND::{result}::{ip}::{uri}::{method}::{httpresponse}::{desc}`

## Exceptions
Each of the above log entries also has an exception equivalent:

`ERROR:root::{timestamp}::{serviceid}::{servicetype}::INBOUND::{result}::{exception}::{ip}::{uri}::{method}::{httpresponse}::{desc}`

`ERROR:root::{timestamp}::{serviceid}::{servicetype}::INTERNAL::{result}::{exception}::{operation}::{desc}`

`ERROR:root::{timestamp}::{serviceid}::{servicetype}::OUTBOUND::{result}::{exception}::{ip}::{uri}::{method}::{httpresponse}::{desc}`

Error log entries are triggered by passing through a key word argument to the respective function for the 'exception' parameter.