# DNS Map Wiki

## Installation and Usage
### Overview
DNS Map provides a web visualization of DNS queries by frequency and geographic location.

It consists of two independent components, the logreader and the visualizer. The logreader is a Python based query parser designed for operation on Linux DNS servers. The visualizer is a web application built on the Document Object Model, and can be accessed as a local file or made public with a webserver.

### Logreader
Logreader uses dnsconf.py for parameters, and main.py to parse DNS logs.
The first line of dnsconf.py contains a field "QUERY_LOG_FILE", which is a string containing the file path for the desired DNS query log file.  
The field "TARGET_DIR" indicates the path for saving formatted output files, which will be CSV files with the naming scheme "dnsViz#" where # is the number of the file, incremented every 100 queries.
The field "QUERY_LOG_FILE" indicates the file for logreader to read in and parse into a CSV. *THIS FILE WILL BE TRUNCATED TO SAVE SPACE*
The location resolution service, IP API, allows only 150 query resolutions per minute.  To remedy this, the logreader will parse only 100 queries a second, and generates a new, numbered file with each loop.

It is not recommended to change the LOG_REGEX in dns_conf, but it will be necessary if the log format for bind changes. If that expression is changed, ensure that the fields MONTH_NUM, IP_NUM, REQ_NAME, FLAGS, REGEX_LEN are correct for the new regex and reflect the new categories.

### Visualizer
index.html contains a section at the top of the main Javascript tag labeled "// config variables //".  This section contains three variables important for configuration.  "sourceFile" is the path to the input file for parsing and display, which must be a CSV file with columns formatted like so:
Day,Month,Year,Timestamp,SourceIP#SourcePort,query,Record Type,+/-(recursion),flags,region,Region Name,Country,Country Code,Lat,Lon,DNSSEC Validation(pass/fail)
The visualizer accepts input CSVs from any source, as long as they are properly formatted.  See /input/ExampleInput.csv for a functional example.
Unless local file access is enabled on your browser, the input file must be located on a webserver for visualization.  If running locally, you can easily start a local server using these options:
#### Windows
Requirements: Node.js, Node Package Manager
To install the http server, use the command `npm install http-server`.

Navigate to the **visualizer** directory on your device, and run `http-server --cors` to start the server.

This command will output the IP addresses and port numbers used to access the server.  
The `--cors` flag is necessary to allow local file access for Javascript.

The **sourceFile** field in /src/index.html should be `http://localhost:port/[input directory]` with the default configuration.

#### Linux
Requirements: Python
Run `python3 -m http.server' and load the page on **http://localhost:8000**.
These instructions should also work for Windows if Python is installed.


