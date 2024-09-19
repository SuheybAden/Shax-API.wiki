# How to use Shax-API
To start up the websocket server, run the shax-api.py file using your system's python installation (`python3 shax-api.py`). Shax-API does not work with python 2.

To change the port that the API uses, modify the line in `shax-api.py` that says `async with websockets.serve(handler, "0.0.0.0", 8765):`, where 8765 can be changed to whatever port you want the websocket server to use.

# Connecting a Client to the API
Make sure that your client has a network connection to the server running the Shax-API. Then it is as simple as connecting to the websocket server using the server's IP address/hostname and port number (ex:`ws:\\192.168.1.14:8765`)