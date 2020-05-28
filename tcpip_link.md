TCPIP Link
==============================

## 1. TUN

* `Open(name string)` opens the specified TUN device, sets to non-blocking mode

## 2. rawfile

1. `GetMTU(name string)` gets the MTU of the network interface device
2. `NonBlockingWrite(fd int, buf []byte)` writes the given buffer to the FD
3. `NonBlockingWrite2(fd int, b1, b2 []byte)` writes up to 2 bytes to the FD
4. `BlockingRead(fd int, b []byte)` reads from a non-blocking FD
