## Data Structures 

* The basic blocks themselves do not have the graph structure.
* Each basic block has a unique nodeId, which can be used to efficiently retrieve the basic block from the proc that owns it.
* Our graph structure only knows about nodeIds. So it is a separate structure that can be built any time.
* We will also store additional info against basic blocks as auxiliary data - either separately or by attaching to graph node. This way different analysis runs can define their own data.

## MIR comparison

* In MIR the basic block has the graph structure embedded.

```
struct bb {
  size_t index, pre, rpost, bfs; /* preorder, reverse post order, breadth first order */
  unsigned int flag;             /* used for CCP */
  DLIST_LINK (bb_t) bb_link;
  DLIST (in_edge_t) in_edges;
  /* The out edges order: optional fall through bb, optional label bb,
     optional exit bb.  There is always at least one edge.  */
  DLIST (out_edge_t) out_edges;
  DLIST (bb_insn_t) bb_insns;
  size_t freq;
  bitmap_t in, out, gen, kill; /* var bitmaps for different data flow problems */
  bitmap_t dom_in, dom_out;    /* additional var bitmaps LICM */
  loop_node_t loop_node;
  int max_int_pressure, max_fp_pressure;
};
```

* `in_edges` are I think what we call predecessors of a basic block.
* `out_edges` are the successors of a basic block.
* `bb_insns` are the instructions.

Compare this to our basic block:

```
/* Basic block */
struct basic_block {
	nodeId_t index; /* The index of the block is a key to enable retrieving the block from its container */
	struct instruction_list *insns;
};
```

