Welcome to the BBOP Graph wiki!

* Overview

  To keep ourselves from repeating, probably the best overview at this
  point is in the README.org file found on the main code site
  [[https://github.com/berkeleybop/bbop-graph][here]]. This wiki covers the big picture and details that are not
  covered in the source code docs, demos, tests, and API docs; for
  those, see Other Resources at the bottom.

* Graphs

   A large chunk of BBOP is devoted to handling graphs--a natural
   development due to the developers' desire to work with and
   visualize ontologies and phylogenic trees.

   The current JS API for graphs can be found [[https://berkeleybop.github.io/bbop-graph/docs/files/model-js.html][here]]. As far as the API
   is concerned, there is a single type of [[https://github.com/berkeleybop/bbop-graph/wiki/Graph][graph]] (not counting
   sub-classes). However, to prevent re-implementing complicated and
   fiddly reasoning in the client, GOlr supplies two types of graphs
   with different purposes in mind: the [[https://github.com/berkeleybop/bbop-graph/wiki/TopologyGraph][topology graph]] and the
   [[https://github.com/berkeleybop/bbop-graph/wiki/TransitivityGraph][transitivity graph]].

* Other Resources

  - [[https://github.com/berkeleybop/bbop-graph][Overview]]
  - [[http://berkeleybop.github.io/bbop-graph/docs/index.html][API docs]]
  - [[https://github.com/berkeleybop/bbop-graph/tree/master/tests/bbop][Unit tests]]
