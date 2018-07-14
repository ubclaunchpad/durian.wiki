# VM

* For comparison operators, we will only use equality, non-equality (to handle NaN appropriately), greater, and greater-equal. Lesser and lesser-equal will be implemented by flipping.

# Bytecode File Format

* Metadata:
  * Magic number (consider versioning?)
  * Maximum number of global values
  * Execution start index
  * Length (?)
* Static data:
  * Strings
  * Function definition:
    * Name
    * Number of parameters
    * Body bytecode
* Instructions