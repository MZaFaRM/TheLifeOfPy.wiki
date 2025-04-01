# Neural Lab
<img src="https://github.com/MZaFaRM/PetriPixel/blob/main/assets/images/docs/neural.png" width="500">
In the Neural Lab, you define how your organisms behave by configuring their sensors, actuators, and neural connections. These connections include hidden neurons, bias neurons, and weights, determining how the organism processes information and reacts to its environment.

> Each sensor and its connections are treated as a forest of trees.
> The actuators with value the same as the actuator with the max value are all selected and actions done.

```py
    def forward(self, inputs):
        activations = {}

        # Step 1: Initialize sensor nodes with input values
        sensor_nodes = [
            node for node in self.node_genes if node.type == NeuronType.SENSOR
        ]
        if len(inputs) != len(sensor_nodes):
            raise ValueError(
                f"Expected {len(sensor_nodes)} inputs, but got {len(inputs)}."
            )

        for node, value in zip(sensor_nodes, inputs):
            activations[node._id] = value

        # Step 2: Initialize other nodes to zero
        for node in self.node_genes:
            if node.type != NeuronType.SENSOR:
                activations[node._id] = 0

        # Step 3: Initialize bias nodes
        for node in self.node_genes:
            if node.type == NeuronType.BIAS:
                activations[node._id] = 1  # Bias nodes always have activation 1

        # Step 4: Identify tree roots (nodes that are not targeted by any connection)
        child_nodes = {
            conn.out_node._id for conn in self.connection_genes if conn.enabled
        }
        root_nodes = {
            node._id for node in self.node_genes if node._id not in child_nodes
        }

        # Step 5: Group connections by their respective trees
        tree_connections = defaultdict(list)
        for connection in self.connection_genes:
            if connection.enabled:
                tree_connections[connection.out_node._id].append(connection)

        # Step 6: Process each tree independently
        def propagate_tree(root_id):
            queue = [root_id]
            visited = set()

            while queue:
                node_id = queue.pop(0)
                visited.add(node_id)

                for connection in tree_connections[node_id]:
                    if connection.in_node._id in visited:
                        activations[connection.out_node._id] += (
                            activations[connection.in_node._id] * connection.weight
                        )
                        queue.append(connection.out_node._id)

        for root_id in root_nodes:
            propagate_tree(root_id)

        # Step 7: Apply activation function to non-sensor nodes
        def activation_function(x):
            return x  # Replace with a non-linear activation if needed

        for node in self.node_genes:
            if node.type != NeuronType.SENSOR:
                activations[node._id] = activation_function(activations[node._id])

        # Step 8: Find the best action per tree
        output_nodes = [
            node for node in self.node_genes if node.type == NeuronType.ACTUATOR
        ]
        tree_best_actions = defaultdict(list)

        for node in output_nodes:
            tree_id = next(
                (root for root in root_nodes if node._id in tree_connections), node._id
            )
            tree_best_actions[tree_id].append((node, activations[node._id]))

        # Step 9: Return the best actuator(s) from each tree
        result = []
        for tree_id, actions in tree_best_actions.items():
            max_activation = max(actions, key=lambda x: x[1])[1]
            result.extend(
                node for node, activation in actions if activation == max_activation
            )

        return result
```