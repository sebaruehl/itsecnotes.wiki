# Cross Site Scripting XSS

## Non-persistent or reflected XSS
User input is send back immediately from the server. If the input contains malicious code it can be executed in the browser after receiving the answer from the server.

## Persistent/stored XSS
The malicious code from the input is stored on the server and will be returned for every request.

## DOM injection/local XSS
Malicious code is executed directly in a client script. The web application on the server is not needed for execution.
