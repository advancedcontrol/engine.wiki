Service modules interface with devices that communicate using the HTTP(S) protocol. Currently HTTP versions 1.0 and 1.1 are supported.

They are similar to [[Device Modules]] with two major differences:

1. It's not recommended to use the common `received` function
2. They do not have a `send` function

This is because HTTP is much more contextual than many protocols. It'll often only return success whereas many custom device protocol responses can be interpreted without knowledge of the original request.

## Sending a Request

Each request should either set the `on_receive` callback option or provide a block for response processing.

| Method | Arguments | Description |
| :--- | :--- | :--- |
| request | verb, path, options = {}, &blk | allows you to pass in a custom verb |
| get | path, options = {}, &blk | |
| post | path, options = {}, &blk |  |
| put | path, options = {}, &blk |  |
| delete | path, options = {}, &blk |  |

```ruby
# Example usage:

def query_position
    # Get request will look like:
    # http://domain.or.ip/api/status_of?coordinates=detailed
    get('/api/status_of', {
        query: {
            coordinates: :detailed
        }
    }) do |data, resolve, command|
        check_response(data) do |resp|
            # Update status (made available to interfaces)
            self[:position] = resp['coords']
        end
    end
end

def check_response(data)
    # Check response status
    # (might have been 500 or 404, depends on what you are expecting)
    if data.status == 200
        begin
            # We're assuming a JSON response and we are passing that data
            # back to the calling function and assuming success at this point
            yield ::JSON.parse(data.body) if block_given?
            return :success
        rescue => e
            logger.print_error e
        end 
    end

    # Fail if there are any issues
    # Obviously this behaviour depends on the service etc
    :abort
end

```

### Request Options

| Option | Example | Effect |
| :--- | :--- | :--- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |