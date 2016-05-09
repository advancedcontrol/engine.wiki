Service modules interface with devices that communicate using the HTTP(S) protocol. Currently HTTP versions 1.0 and 1.1 are supported.

They are similar to [[Device Modules]] with two major differences:

1. They do not have a common `received` function
2. They do not have a `send` function

This is because HTTP is much more contextual than many protocols. It'll often only return success whereas many custom device protocol responses can be interpreted without knowledge of the original request.

## Sending a Request

| Method | Arguments | Description |
| :--- | :--- | :--- |
| request |  |  |
| get |  |  |
| post |  |  |
| put |  |  |
| delete |  |  |

