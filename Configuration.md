## Configuration

The dashboard widget requires details of the backend service to be configured. Navigate to the pfSense dashboard, and click the "Settings" button icon in the top-right of the widget's panel. Enter in the base URL of backend service, including the port. By default, the port is configured to run on 9999. If you are running the backend on the pfSense host itself the URL would be http://localhost:9999. If the backend service is running on a different host, enter the hostname or IP address of the host. For SSL / TLS support, enter the URL with the https protocol (refer to the backend service configuration section for Furter details).

If you have changed any of the endpoint paths in the backend service configuration, ensure that these are reflected in the widget configuration. 
The widget requires the API key for the backend service. Please note that this is NOT the token issued by IP2Location.io, but the API key configured in the backend service.

You may limit the number of log entries processed by the widget/backend service by entering a value in the "Number of entries" field. The default is 500. Additionally, you may specify the time period of the log entries to process, by entering the number of seconds in the past to process. The default is 90 seconds. Adjust these values to suit your network usage and environment. The widget will send [ x ] number of entries or [ x ] seconds of entries, whichever is reached first. It is also possible to limit the entries by interface and action type. By default, all interfaces and action types are processed. The widget reuses the same logic applied by the standard pfSense dashboard widget for filtering log entries.

Finally, the frequency of updates can be configured. The default is 15 seconds. This value specifies the number of seconds between the widget sending a request to the backend service for updated geolocation information and the widget updating the dashboard with the response.

Refer to docs/CONFIGURATION.md for configuration options. To generate a sample configuration file as a starting point run:
```
./bin/ip2location-pfsense config create
```



| Option<br />(ENV setting)                           |      | Desecrption                                                  | Default                     |
| --------------------------------------------------- | ---- | ------------------------------------------------------------ | --------------------------- |
|                                                     |      | **General service settings**                                 |                             |
| debug<br />IP2L_DEBUG                               |      | (boolean) run in debugging mode, outputing informational and trace level log messages to stdout. | false                       |
| installation_path<br />IP2L_INSTALLATION_PATH       |      | (string) the path / location the service is installed,       | .                           |
| jsonlogs<br />IP2L_JSONLOGS                         |      | (not currently in use) output logs in a structured form      | false                       |
| loglevel<br />IP2L_LOG_LEVEL                        |      | (not currently in use) specify the level or severity of logging output. | debug                       |
|                                                     |      |                                                              |                             |
| ip2api                                              |      | **IP2Location API settings**                                 |                             |
| ip2api.key<br />IP2L_IP2API_KEY                     |      | ip2location.io API key - sign-up for a free account at http://www.ip2location.io/ |                             |
| ip2api.max_errors<br />IP2L_IP2API_MAX_ERRORS       |      | (int) the number of API errors before the service terminates itself. <br />Set to 0 to disable (not recommended). | 5                           |
| ip2api.plan<br />IP2L_IP2API_PLAN                   |      | (not currently in use)                                       |                             |
| ip2api.url<br />IP2L_IP2API_URL                     |      | (url) the URL to the IP2Location API                         | https://api.ip2location.io/ |
| ip2api.use_counters<br />IP2L_IP2API_USE_COUNTERS   |      | (boolean) if enabled by setting to true, the service will limit the number of calls made to the IP2Location.io API service to remain within the specified limits. If monthly is specified, counters will reset on a monthly basis with the number of calls remaining proratated over the number of remaining days until they are reset. |                             |
| ip2api.max_monthly<br />IP2L_IP2API_MAX_MONTHLY     |      | (int) Specify the limit for the total number of calls per month. At the beginning of the month, this number will be divided by the average nmber of days in a month (365/12) and daily limits will be applied to requests. Monthly counts are based on calendar months and are reset at midnight, 1st of each month. | 30,000                      |
| ip2api.max_daily<br />IP2L_IP2API_MAX_DAILY         |      | (int) Specify a lower bound or limit per day. Calls to the API will be blocked once this limit is reached, if set and if lower than the prorated monthly calls per day. Daily counts are reset at midnight every 24 hours. | 1,000                       |
| ip2api.max_perhour<br />IP2L_IP2API_MAX_PERHOUR     |      | (int) Similarly, if set this limit will apply per hour, if lower than both the number of prorated calls per day or per month. Hourly counts are reset on the hour - e.g. xx:00. |                             |
| ip2api.counters_file<br />IP2L_IP2API_COUNTERS_FILE |      | (string) the path and filename to maintain counts. If this file is missing or deleted, all counters will be reset. | ./counters.yaml             |
|                                                     |      |                                                              |                             |
----------------------

|                                                     |                                   | ** Service related settings **                               |                             |
| service.bind_host<br /><br />IP2L_SERVICE_BIND_HOST |                                   | (string) the IP address on the host to bind to. if bound to 127.0.0.1 the service will only be accessible to the host unless using a reverse proxy to allow communication with the pfSense host. May be set to 127.0.0.1 if runing on the pfSense host. | 0.0.0.0                     |
| service.bind_port<br />IP2L_SERVICE_BIND_PORT       |                                   | (string) TCP port number to serve HTTP API requests requests and HTTP pages. | 9999                        |
| service.healthcheck<br />IP2L_SERVICE_HEALTHCHECK   |                                   | (string) GET endpoint path for heath check calls             | /health                     |
| service.ingest_logs<br />IP2L_SERVICE_INGEST_LOGS   |                                   | (string) POST endpoint path for the ingestion of pfSense filter.log entries | /api/filterlogs             |
| service.ip2l_results<br />IP2L_SERVICE_IP2L_RESULTS |                                   | (string) GET endpoint path for the querying and retrieval of result sets based on the supply of the resultsid as a query parameter | /api/results                |
| service.ip_requests<br />IP2L_SERVICE_IP_REQUESTS   |                                   | (string) GET endpoint path for requesting details of a single IP address, supplied as a query parameter | /api/ip2location            |
| service.ip2geomap<br />IP2L_SERVICE_IP2GEOMAP       |                                   | (string) endpoint to serve HTML pages for interacting with the service, including configuration, monitoring, querying and export of data | /index.html                 |
| service.use_ssl<br />IP2L_SERVICE_USE_SSL           |                                   | (boolean) configures the API endpoints to use SSL/TLS, if set to true the path to a valid signed certificate and private key must be supplied. | false                       |
| service.ssl_cert<br />IP2L_SERVICE_SSL_CERT         |                                   | (string) full path and filename of the SSL certificate       | (null)                      |
| service.ssl_key<br />IP2L_SERVICE_SSL_KEY           |                                   | (string) full path and filename of the SSL certificate's private key | (null)                      |
|                                                     |                                   |||


