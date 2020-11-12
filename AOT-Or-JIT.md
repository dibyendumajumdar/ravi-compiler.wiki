# AOT or JIT

Assuming we are able to compile Lua source then how do we hook everything up with Lua?

## Lua Load

The Lua load function compiles Lua code and leaves a closure on the stack representing the main chunk.
This closure has a proto attached to it, which also references all the child protos.

## Lua function calls

The OP_CLOSURE opcode creates a closure from given proto and sets this to a variable.

## JIT mode

In JIT mode we need to behave like load, e.g. we could have a special JIT load api.
For each proc we need to create Proto structure and associate the code with it.
For the top level chunk we need to create a closure and associate the top level proto with it.
The load must push the closure to the Lua stack.
App appropriate GC marks need to be set.

## AOT mode

Not exactly sure how this would work. We want to compile everything and link it - but until it is 'required' we don't to execute the chunk.

Here is one way we could do it.

The generated C code for the Lua chunk, should also include, as an epilogue, code to construct the protos, and the closure object, and this code should be invoked by the open call to construct and push the Lua closure on to the stack.


## Interfacing with Lua without a hard link

This can be done by using a API callback approach. Our compiler api needs to accept a vtable of functions we can use to do things like create Proto objects, or LClosure objects.
