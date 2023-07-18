# Serverless Layout Adaptation with Memory-Bounds and User Constraints (SLAMBUC)

In the context of serverless computing, function fusion is a novel, high-level approach to improve
performance and at the same time reduce the operational cost of serverless applications consisting
of stateless, ephemeral functions. This is achieved by grouping, encompassing, and assembling connected
FaaS functions into separate composite components representing the deployable software artifacts that
are provisioned by the serverless frameworks in the same way as other single functions.
In addition, different user-defined Quality of Service (QoS) constraints should be also taken into
account, e.g., overall response time of the application or an end-to-end latency constraint on the critical 
path in the application's call graph.

Under the hood, this problem can be formalized as the partitioning of the application call graph (DAG)
into disjoint, connected subgraphs in a cost-efficient manner, while specific requirements imposed by
the user and the platform (flavors) itself need to be satisfied.

In this package, we designed, implemented, and collected various partitioning algorithms tailored to
tree-shape serverless applications with different runtime complexity, considering communication
parameters and requirements. Our main objective is to find the cost-optimal grouping of functions 
concerning node and edge-weighted trees and cost/memory/latency models based on public cloud frameworks,
whereas each flavor imposes an upper limit on the available operative memory.
Moreover, a user-given latency constraint has to be fulfilled on the tree's critical path, which is
defined as the subchain between the first/front-end function and a predefined leaf node.

## Package structure

* [slambuc](slambuc) - [Main package]
    * [alg](slambuc/alg) - [algorithms]
        * [chain](slambuc/alg/chain) - [Single Chain Partitioning]
            * [dp](slambuc/alg/chain/dp) - [dynamic programming]
            * [ser](slambuc/alg/chain/ser) - [linear programming]
        * [ext](slambuc/alg/ext) - [External algorithms and Baselines]
        * [service](slambuc/alg/service) - [Service Properties]
        * [tree](slambuc/alg/tree) - [Tree Partitioning]
            * [dp](slambuc/alg/tree/dp) - [chain-based algorithms]
            * [layout](slambuc/alg/tree/layout) - [general partitioning]
            * [par](slambuc/alg/tree/par) - [parallel executions models]
            * [ser](slambuc/alg/tree/ser) - [serialized execution models]
    * [gen](slambuc/gen) - [Input Generators]
        * [cluster](slambuc/gen/cluster) - [data-parallel job trees]
        * [microservice](slambuc/gen/microservice) - [serverless trees]
        * [random](slambuc/gen/random) - [random trees]
    * [misc](slambuc/misc) - [Miscellaneous utility codes]
* [tests](tests) - [tests]
* [validation](validation) - [Validation Framework]
    * [data](validation/data) - [generated test data]
    * [results](validation/results) - [measured result files]

## License

SLAMBUC is an open-source software licensed under [Apache 2.0](LICENSE).