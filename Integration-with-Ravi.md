# Integration with Ravi

## Goals

* Ravi should be able to invoke the compiler library using a `load` function, supplying the source as the argument.
* The compiler library needs to be able to construct the data structures such as closure, proto, etc. in Ravi runtime.

## Ravi Compiler Interface

To facilitate the compiler and Ravi interaction, we have an interface defined in [ravi_api.h](https://github.com/dibyendumajumdar/ravi-compiler/blob/master/include/ravi_api.h). This interface is used by Ravi to invoke the compiler.

The interface definition is reproduced below.

```
typedef struct lua_State lua_State;
typedef struct Proto Proto; /* Function prototype in Ravi/Lua */

typedef int (*lua_CFunction)(lua_State* L);

struct Ravi_CompilerInterface {
	void *context; /* Ravi supplied context */
	const char *source; /* Source to be compiled */
	size_t source_len; /* Size of source */
	const char *source_name; /* Name of the source */
	Proto *main_proto; /* Main proto that will represent Lua chunk, must be set by Ravi */

	/* ------------------------ Following apis are for manipulating Lua data structures ---------------- */
	/* Create new proto - this will become a child of the parent */
	Proto *(*lua_newProto) (void *context, Proto *parent);
	/* Add a string constant to Proto and return its index, information may be added to string->userdata */
	int (*lua_newStringConstant) (void *context, Proto *proto, struct string_object *string);
	/* Add an upvalue. If the upvalue refers to a local variable in parent proto then idx should contain
	 * the register for the local variable and instack should be true, else idx should have the index of
	 * upvalue in parent proto and instack should be false.
	 */
	int (*lua_addUpValue) (void *context, Proto *f, struct string_object* name, unsigned idx, int instack,
		     unsigned typecode, struct string_object* usertype);
	/* Set the given function */
	void (*lua_setProtoFunction)(void* context, Proto* p, lua_CFunction func);
	/* Mark the function as var arg */
	void (*lua_setVarArg)(void *context, Proto* p);
	void (*lua_setMaxStackSize)(void *context, Proto *p, unsigned max_stack_size);
	void (*lua_setNumParams)(void *context, Proto *p, unsigned num_params);

	/* ------------------------ Following apis are for compiling code -------------------------------- */
	void (*init_C_compiler)(void *context);
	/* Compile the C code and return a module */
	void *(*compile_C)(void *context, const char *C_src, unsigned len);
	void (*finish_C_compiler)(void *context);

	/* Return a C function pointer by name
	 * module - as returned by compile_C().
	 */
	lua_CFunction(*get_compiled_function)(void *context, void *module, const char* name);

	/* ------------------------ Debugging and error handling ----------------------------------------- */
	void (*debug_message)(void *context, const char *filename, long long line, const char *message);
	void (*error_message)(void *context, const char *message);
};

RAVICOMP_EXPORT int raviX_compile(struct Ravi_CompilerInterface *compiler_interface);
```

The exported function `raviX_compile()` is implemented by the compiler library.

The functions in this interface are provided by the host Ravi environment. These functions support all the data structure manipulations as well as C to binary translation that is expected to be implemented by the host Ravi environment.