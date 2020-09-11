You should first install the Shortgram Python API module here. (todo: add pypi link)

Once you did that, create a new Python file and import the module by typing:
```py
from shortgram import Client
```

Then, create a new Client and connect to a room by typing:
```py
client = Client()
room = client.get_room("ROOM_NAME") # Replace "ROOM_NAME" with the room you wish to connect to
```