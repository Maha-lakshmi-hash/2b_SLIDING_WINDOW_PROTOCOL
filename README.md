# 2b IMPLEMENTATION OF SLIDING WINDOW PROTOCOL
## AIM
To implement a program to illustrate the mechanism of sliding window protocol
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM

Developed by : **MAHA LAKSHMI K**

Reg no : **212225040220**

### Client
```python
import socket
s = socket.socket()
s.bind(('localhost',8002))
s.listen(5)
c, addr = s.accept()
ListSize = int(input("Enter the number of frames to send : "))
List = list(range(ListSize))
WindowSize = int(input("Enter Window Size : "))
st, i = 0, 0
while True:
    while(i < ListSize):
        st += WindowSize
        c.send(str(List[i:st]).encode())
        Acknowledgment = c.recv(1024).decode()
        if Acknowledgment:
            print(Acknowledgment)
            i+=st

```

### Server
```python
import socket
s = socket.socket()
s.connect(('localhost', 8002))
while True:
    print(s.recv(1024).decode())
    s.send("Acknowledgement received from the server".encode())
```

## OUPUT
### client output:
<img width="410" height="190" alt="2B cli" src="https://github.com/user-attachments/assets/078f153f-ce67-4065-bece-0b5c9d3b402f" />

### server output:
<img width="400" height="163" alt="2B_ser" src="https://github.com/user-attachments/assets/fecf15c4-56d3-4f69-9bec-f07ae3ecad41" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
