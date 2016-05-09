## Overview

### Generating Modules / Drivers

1. run `rails g module Module/Scope/AndName`
2. This creates a file: `app/modules/module/scope/and_name.rb`

Running the commands above will generate:

```ruby
module Module; end
module Module::Scope; end

class Module::Scope::AndName
    include ::Orchestrator::Constants  # On, Off and other useful constants
    include ::Orchestrator::Transcoder # binary, hex and string helper methods

    def on_load
        # module has been started
        on_update
    end
    
    def on_unload
        # module has been stopped
    end
    
    def on_update
        # Called when class updated at runtime
        # or configuration relating to this module has changed (settings etc)
    end
end
```

### How Drivers Work

Drivers are ruby classes that define device protocols. They are used to communicate with and track state of a device or service and make the functions available through a common interface.

A device, in Engine, is an instance of a driver, paired with an IP address or URI. Engine manages the connection and performs the IO.

Drivers can request data to be sent to the endpoint it is communicating with. Metadata is provided with each request that describes the expected behaviour of the device being communicated with.
This metadata indicates whether a request should block until a response is received, timeouts, how many times it can be retried before giving up, how many responses can be ignored from the endpoint etc

Engine queues requests so that you can write code that is easy to reason with

For example, controlling a projector from a logic module:

```ruby
projector = system[:Projector]
if projector.power? do
    projector.power On if projector[:power] == Off
    projector.switch_to :hdmi
    projector.volume 60
end
``` 

All public functions will be exposed to both external UI and logic modules except for callbacks like `on_load` or `received`.

## Further Reading

* [[Driver Discovery]]
* [[Device Modules]]
* [[Service Modules]]
* [[Logic Modules]]
* [[Utilities and Helpers]]
* [[Response Tokenisation]]
* [[Advanced Topics]] - inter-driver comms, logging and security
