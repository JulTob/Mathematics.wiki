# WHY eigenvectors/eigenvalues are important

- ### Simplification:
  - When you find eigenvectors and eigenvalues, you simplify an entire, complicated transformation into a set of simple stretches or compressions along independent directions.

```mermaid
flowchart TD
   Mass1[(Mass1)]
   Mass2[(Mass2)]
   Wall1@{ shape: trap-t, label: "Wall" }
   Wall2@{ shape: trap-b, label: "Wall" }
   Wall1 o--|Spring|--o Mass1
   Mass1 o--|Spring|--o Mass2   
   Mass2 o--|Spring|--o Wall2
```