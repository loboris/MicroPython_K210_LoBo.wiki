# network module

<br>

## Class requests

<br>

> The Hypertext Transfer Protocol (HTTP) is an application protocol for distributed, collaborative, hypermedia information systems. HTTP is the foundation of data communication for the World Wide Web, where hypertext documents include hyperlinks to other resources that the user can easily access, for example by a mouse click or by tapping the screen in a web browser. HTTP was developed to facilitate hypertext and the World Wide Web.

**requests** module enables trasfering data between K210 MicroPython and the remote http server.<br>

### Features

* **GET**, **HEAD**, **POST**, **PUT**, **PATCH** and **DELETE** methods are supported.
* Using **secured** http (SSL/TLS) is supported (with WiFi interface only).
* Flexible **POST** method supporting sending **multipart** data (from MicroPython dictionary) and Base-64 encoded data.
* Status, headers and response data are provided as a result
* Receiving response data into file is supported
<br>

## Methods

<br>

All http methods returns the result in the form of 3-item tuple: **`(status, header, response)`**.<br>
**status** http operation result code<br>
**header** string, http response headers<br>
**response** bytearray, http response body<br>
If response to file was requested, **response** will be the string `"Saved to file '<file_name>', size=<file_size>"`.

<br>

### requests.get(url [, file] [,bufsize])

Sends **GET** request to the server.

**url** string containing the server address and optional parameters.<br>
**file** optional, string containing the file name to which to save the response
**bufsize** optional, size of the temporary buffer used during transfer; default: 1536<br>

Returns the result tuple.

### requests.head(url)

Sends **HEAD** request to the server.

**url** string containing the server address and optional parameters.<br>

Returns the result tuple. Only the status and header are returned.

### requests.post(url, params [, args])

| Argument | Description |
| :---: | :--- |
| `url` | string containing the server address, IP or domain name can be used |
| `params` | POST request parameters<br>`params` can be **string** (only if `multipart=False` or **dictionary**<br>If `multipart` is `False` and `params` are _dictionary_, the parameters will be **url-encoded**<br>Valid dictionary value that can be sent are: **string**, **int**, **float** or **buffer object**<br>If a **string** dictionary parameter is an existing file name, the file will be sent |
| `file` | optional, file name to which to save the response to<br>Default: not used |
| `multipart` | optional, if set to `True` sends the multipard data request<br>Default: `False`<br>If `multipart` is `False`, data are sent as `"Content-Type: application/x-www-form-urlencoded"`<br>If `multipart` is `True`, data are sent as `"Content-Type: multipart/form-data"` |
| `base64` | optional, if set to `True` sends the **buffer object** parameter from **multipart** parameters as base64 encoded<br>Default: `False` |
| `bufsize` | optional, size of the temporary buffer used during transfer<br>Default: 1536 |

### requests.put(url, data)

Sends **PUT** request to the server.

**url** string containing the server address.<br>
**data** string to be sent to the server

Returns the result tuple.

### requests.pachh(url, data)

Sends **PATCH** request to the server.

**url** string containing the server address.<br>
**data** string to be sent to the server

Returns the result tuple.

### requests.delete(url, data)

Sends **DELETE** request to the server.

**url** string containing the server address.<br>
**data** string to be sent to the server

Returns the result tuple.

<br>

### requests.certificate(cert)

Load servers' Certificate from file `cert` if needed for `https` operations.


### requests.debug(True|False)

Enable or disable printing requests log messages.<br>
The desired log level must also be set with machine.loglevel().


### requests.bodybuffer([size])

Get (if no argument provided) or set the size of the response buffer.<br>
Range: 4096 ~ 524288<br>
Default: 64 KB<br>
The response buffer is used when the http response is not received into file.


