# EX01 Developing a Simple Webserver

# Date:22-11-2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
```
from http.server import HTTPServer, BaseHTTPRequestHandler

content = '''
<!DOCTYPE html>
<html>
<head>
    
    <title>TCP/IP Protocol Suite</title>

    <style>
        body {
            font-family: Arial;
            background-color: Navy;
            text-align: center;
            padding: 20px;
        }

        h1 {
            color: White;
        }

        p {
            font-size: 17px;
            color: White
        }

        table {
            width: 85%;
            margin: 25px auto;
            border-collapse: collapse;
            background-color: Pink;
        }

        th, td {
            border: 1px Solid black;
            padding: 14px;
        }

        th {
            background-color: Yellow;
            color: black;
        }

        tr:nth-child(odd) {
            background-color: Red;
        }
    </style>
</head>

<body>
    <h1>KIRAN P 26014662<h1>
    <h1>TCP/IP Protocol Suite</h1>

    <p>
        TCP/IP is a collection of protocols used
        for communication between computers over networks.
    </p>

    <table>
        <tr>
            <th>TCP/IP Layer</th>
            <th>Protocols</th>
        </tr>

        <tr>
            <td>Application Layer</td>
            <td>HTTP, HTTPS, FTP, SMTP, DNS, DHCP, SSH</td>
        </tr>

        <tr>
            <td>Transport Layer</td>
            <td>TCP, UDP</td>
        </tr>

        <tr>
            <td>Internet Layer</td>
            <td>IP, ICMP, IGMP</td>
        </tr>

        <tr>
            <td>Network Access Layer</td>
            <td>Ethernet, Wi-Fi, PPP, ARP</td>
        </tr>

    </table>

</body>
</html>
'''



class MyServer(BaseHTTPRequestHandler):

    def do_GET(self):
        print("Get request received...")
        self.send_response(200)
        self.send_header("content-type", "text/html")
        self.end_headers()
        self.wfile.write(content.encode())


print("This is my webserver")
print("KIRAN P 26014662")

server_address = ('', 8000)

httpd = HTTPServer(server_address, MyServer)

httpd.serve_forever()


```
# OUTPUT:

![alt text](fwadex1.png)
![alt text](fwadex1out.png)

# RESULT:
The program for implementing simple webserver is executed successfully.
