# Graph Coloring Simulation

Interactive visualization of the graph coloring problem using the greedy coloring algorithm.

## Features

- Generate random graphs (sparse or dense)
- Drag and drop nodes to customize layout
- Animated greedy coloring algorithm
- Real-time color count display
- Reset functionality

## Usage

1. Open `Graph_Coloring_Simulation.html` in a web browser
2. Click **"Generate Graph"** to create a random graph
3. (Optional) Drag nodes to rearrange the layout
4. Click **"Start Coloring"** to run the greedy coloring algorithm
5. Click **"Reset Layout"** to restore original positions

## How It Works

- Generates random graphs with configurable number of nodes
- Uses greedy algorithm to color nodes
- Ensures no two adjacent nodes have the same color
- Displays minimum number of colors required

## Tech Stack

HTML5 Canvas, JavaScript, CSS3

## Graph Coloring Algorithm

The simulation uses a greedy approach:
1. Visit each node sequentially
2. Check colors of neighboring nodes
3. Assign the first available color not used by neighbors
4. Generate new color if all existing colors are used
