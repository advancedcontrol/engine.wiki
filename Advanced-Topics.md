## Inter-driver communication

Engine guarantees that only a single thread will access driver code at any point in time. During normal use.
So communication between driver instances is proxied and scheduled to ensure serial access. Furthermore the driver in question might not even be running on the same server.

Because of this, all calls are asynchronous and always return a promise which allows you to access the return value of the function call or catch any errors that might have occurred (error catching is optional and the error will be logged).

Driver instances are grouped by Systems that provide metadata on how to access the driver instances.

i.e A system may be defined with some drivers as follows:

| Driver | Generic Name | Other details |
| :---         |     :---     |          :--- |
| NEC Display | Display |  |
| Samsung Display | Display |  |
| Room Logic | Room |  |
| CBus Lights | Lights |  |
| GlobalCache Relays | Blinds | if blinds are being controlled via relay |

NOTE:: Devices are not aware of the systems they are in. Only logic modules have this information.

So to access the samsung display from the Room Logic you would perform the following: (Strings or Symbols can be used)
* `system.get(:Display, 1)`
* `system.get_implicit(:Display_1)`
* `system[:Display]` (shortcut for the first index)

To get the result of a request we use the returned [promise](http://documentup.com/kriskowal/q/)

```ruby
system[:Display].firmware_version.then do |version|
    logger.info "Display firmware is #{version}"
end
```

If you want to communicate with a driver in another system you need to know the system id or system name of that system.

* `systems('sys_1-10A')[:Display]`
* `lookup_system('Ant Building - Room 213')[:Display]` (not recommended as it is slower and the name can be changed)


## Logging



## Security
