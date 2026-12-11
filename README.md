# Biofabric Graph Workspace

Software for visualising clique and community motifs modelled using integer linear programming (ILP) in BioFabric visualization.

  
## Features

- Graph visualization using BioFabric and Node-Link layouts.
- ILP model formulation for optimal ordering of nodes in clique and community motifs.
- Three optimization algorithms for clique ordering:
  - **min**: legacy formulation that minimizes the selected ordering objective.
  - **max**: legacy formulation that maximizes the selected ordering objective.
  - **max-2**: new formulation that is more efficient in terms of execution time at comparable results.
- Generation of graphs and datasets of graphs with configurable sizes and densities.
- Reusable pipelines and scheduled execution of ILP tasks across graph datasets.
- Saving and loading analysis snapshots for later comparison.
- Analysis of graph sets with an overview of metrics, aggregate statistics, and a preview of results before a more detailed inspection.
- Interactive visualization of complete and failed solving results, with comparison between ILP and Node-Link layouts.
- Visualization based on the adjacency matrix for inspecting graph structure and node ordering.
- Page for side-by-side matrix comparison, useful for comparing adjacency matrices and generated or solved layouts.
- Application of motif simplification to the resulting visualizations.

## Usage
Workspace has the following views:
- **Graph**: Visualize graphs using Node-Link layouts and inspect their structure and relationships.
- **Pipeline**: Configure ILP pipelines, select an optimization algorithm (`min`, `max`, or `max-2`), and run Gurobi on loaded graphs.
- **Dataset**: Generate and manage datasets of graphs with configurable sizes, densities, and clique characteristics.
- **Generator**: Create and customize graph generators and preview the generated graph instantly.
- **Scheduler**: Schedule ILP solving tasks, monitor execution progress, and manage active or completed queue entries.
- **Analysis**: Explore graph-set results through metrics, aggregate statistics, descriptive summaries, and a compact preview of each result. The preview includes structural properties, clique-related indicators, objective values, and execution time information.
- **Matrix Comparison**: Compare matrices side by side and inspect the graph representation based on the adjacency matrix.
- **Results**: Compare BioFabric visualizations from ILP solving with the Node-Link layout and apply motif simplification.

## Main Workflow
1. Load or generate a graph in the Graph view.
2. Create a pipeline in the Pipeline view to formulate the ILP model and run Gurobi on the loaded graph.
3. Analyze the results in the Results view, comparing the BioFabric visualization from ILP solving with the Node-Link layout, and apply motif simplification if desired.

![Main Workflow](./res/workflow.jpg)

## Optimization Algorithms

The ILP formulation can be launched with one of three optimization modes:

- **min**: legacy formulation that minimizes the objective associated with the ordering model.
- **max**: legacy formulation that maximizes the objective associated with the ordering model.
- **max-2**: new formulation, more efficient in terms of execution time and able to produce results equivalent to the legacy algorithms.

The available algorithm can be selected from the Pipeline and Scheduler views when configuring a solving task. For comparable results, **max-2** is the preferred option because it requires less solving time than `min` and `max`.

## Experimental Workflow
The software also supports an experimental workflow for generating and analyzing sets of graphs:
1. Generate a dataset of graphs with varying sizes and densities in the Dataset view.
2. Launch ILP solving tasks for the generated graphs using the Scheduler view.
3. Analyze the results in the Analysis view, comparing the properties and characteristics of the graphs based on different metrics and parameters.

## Tecnological Stack

- **Frontend**: Html, CSS, JavaScript
- **Backend**: Node.js, Express
- **Solver**: Gurobi (for ILP solving)

  

## System Architecture

The system is structured in a client-server architecture. The backend server handles ILP model formulation, graph generation, and analysis, while the frontend provides an interactive interface for users to visualize and explore the results. The server exposes RESTful APIs for communication between the frontend and backend, allowing for efficient data exchange and seamless user experience. The ILP models are solved using Gurobi.

![System Architecture](./res/system_architecture.jpg)

  

## Requirements

- Node.js
- npm
- Gurobi Optimizer 

  

## Quick Start

```bash
npm install
npm start
```

Open the browser and navigate to http://localhost:3000 to access the application.
The port can be configured in the server.js file if needed.