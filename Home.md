The motivation for this repository is to create a generic linear algebra library that extends to different container types. 
It has to work correctly first; performance comes in second. I am currently developing this myself as part of learning 
numerical linear algebra by doing. If ever you read this, I'd love to hear your suggestions to improve this project.

The vision for the type hierarchy is this:


Matrix Object Hierarchy

```mermaid
flowchart TD;
BaseMatrix --> SquareMatrix --> DiagonalMatrix --> IdentityMatrix;
DiagonalMatrix --> ScalarMatrix;

BaseMatrix --> RectangularMatrix --> RowMatrix;
RectangularMatrix --> ColumnMatrix;

BaseMatrix --> SparseMatrix;
BaseMatrix --> ZeroMatrix;
```

What needs to be done to realize this:
- [ ] Define a lightweight type that carries this relationship

---
At the moment this project is implemented in the `std::vector` type to represent vectors and matrices. 
The vision is to define an interface via concept and generalize collection type.  