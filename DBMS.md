### ACID stands for Atomicity, Consistency, Isolation, and Durability, which is an enterprise-grade transaction quality and one of the reasons why SOAP is still used when exchanging sensitive information in enterprise architectures.

### ACID compliance means that transactions meet the following requirements:

* Atomicity. Multiple connected transactions either work as a single unit or don’t work at all. Sometimes this is called an all-or-none approach. This set of transactions is compared to an atom, which consists of multiple tightly connected elements.

* Consistency. If some part of a transaction fails, the system rolls back to its initial state.

* Isolation. Transactions are independent of each other.

* Durability. Even if the system fails, completed transactions remain.