# General concepts

* Event driven
* Single thread
* Non-blocking I/O
* The event loop

# Event emitters

EventEmitter is synchronous, and that means the callback is called on every cycle of the for loop

    const EventEmitter = require('events').EventEmitter
    let emitter = new EventEmitter()
    emitter.on('numberAdded', n => console.log(n * 2))
    for (let i = 0; i < 10; i++) {
      emitter.emit('numberAdded', i)
    }

Asynchronous version is `emitter.on('numberAdded', n => setImmediate(() => console.log(n * 2)))`
