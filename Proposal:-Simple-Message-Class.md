## Goals

- A flexible-sized, minimal header with minimal meta data
- Versioning so the user can be responsible for the additional meta data

## API

### Arduino
Similar API in app libraries.

#### Encode

```c
TheThingsMessage msg;

// Set an optional version (defaults to 0, max 255)
// msg.setVersion(2);

float val = 1234.56;

// Push value with min/max/precision to minimize needed bytes
msg.push(val, 1000, 1500, 2);

// Push value by index with default min/max/precision for float
// msg.push(val);

ttn.sendBytes(msg.payload, msg.sizeof);

// Use new method that does the above under the hood
// ttn.sendMessage(msg);
```

#### Decode

```c
void onMessage(bytes, size, port) {
  TheThingsMessage msg(bytes, size);
  
  int version = msg.version;
  
  float val;
  
  // Get value by index
  val = msg.get(0, 1000, 1500, 2);
  
  // Get value by index with default min/max/precision for float
  // val = msg.get(0);
}

// Use new onMessage proto that get the message
// void onMessage(message) {}
```

## Architecture

The message is encoded as follows from RTL:

- One byte for version (0 - 255)
- Multiple bytes to indicate start of values
  - Doesn't need to be fixed number of bytes because...
- Values in reverse order (read from LTR)

An example byte message:

```
01110101 00110000 | 0000010 01100010 01011010 00000000 | 01001110 00100000 | 01000101 | 0000010
```

Which is initially decoded to:

- Version: 2
- Values:
  0. 30000
  1. 40000000
  2. 20000

The idea of the version is that the user can be made responsible to know what the values mean and more importantly their min/max/precision. By passing the same min/max/precision to the `get()` method as the `push()` method they get the original value without needing to store this meta data in the message itself.

> In Arduino the class has an overload method for each type. In other languages we will need functions like `pushFloat()` and `getFloat()`.
