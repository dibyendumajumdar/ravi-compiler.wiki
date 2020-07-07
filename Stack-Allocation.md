When can we allocate variables on the stack.

1. No GC needed. GC needs to scan the Lua stack. We could in theory do GC-able objects too but then we will have to write stuff to Lua stack whenever there is a chance that control might flow away from us. 

2. Variable did not escape - i.e. there is no up-value reference.