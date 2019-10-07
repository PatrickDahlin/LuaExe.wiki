After the AST is generated and the syntax is validated we can start generating IR code that will be parsed down to assembly.
The reason for the use of an Intermediate Representation is to get a structured data object that has more specific instruction-like syntax and can be optimized/reordered for faster runtimes.
This step also figures out the stack-allocated variables and their locations which will be needed when assembling.

The structure of the IR is as follows:
```
stack:
  - name: "a", size: 64
  - name: "b", size: 64
  - mov: [rsp-0], 1
  - mov: [rsp-64], 4
  - add [rsp-0], [rsp-64]
```
Note that this example doesn't necessarily represent the notation that is used in the lua tables.
