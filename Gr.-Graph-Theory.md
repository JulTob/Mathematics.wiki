# Graph Theory

## Bridges of Königsberg

Graph theory began in 1736 when Leonard Euler (1707-1783) solved the problem of the Bridges of Königsberg.

The question was to find a walking path, leaving and arriving home, that goes through the seven bridges of Königsberg, laid as follow:

```Ada
████████████████████████████████
██░░░░░░░║░░░░░║░░░░░░░░░║░░░░░░░░░
░░░░░░████████████════███████░░░░░░
██░░░░░░║░░░░║░░░░░░░░░░║░░░░░░░░░
████████████████████████████████
```
To Prove that there is no such path, he discarded the unnecessary issues of the problem. He realized that this was a _connection_ problem. As such it could be represented as:
```mermaid
flowchart LR

 N[North] 
 I1[Island1]
 I2[Island2]
 S[South]

 N---I1
 N---I1
 N---I2
 I1---I2
 S---I1
 S---I1
 S---I2

```

This is a graph with four vertices (the territories)