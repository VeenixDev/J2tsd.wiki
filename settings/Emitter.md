# Emitter

J2Tsd has different types of emitters, these define how every .class file get handled.  
The `AUTODETECT` type for example automatically detects the type of the .class file, it will handle the files as described in the table below.

| Type                 | Class     | Interface | Enum      |
| -------------------- | --------- | --------- | --------- |
| `AUTODETECT`         | Class     | Interface | Enum      |
| `CLASS`              | Class     | Class     | Class     |
| `ENUM`               | Enum      | Enum      | Enum      |
| `INTERFACE`          | Interface | Interface | Interface |
| `INTERFACE_AS_CLASS` | Class     | Class     | Enum      |