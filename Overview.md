This chapter aims provide an overview of the main features of NuStudio which includes a brief explanation in how the features are organized in the main window.

## Main Window
This the main window of NuStudio:
(screenshot)
Except the menu and tool bar, all window tools can be customized according to your taste. This means that you can move, resize, or hide any window tool.
Let’s introduce some tools…

## Node Selector/Modifier
(screenshot)
This tool is certainly the essential tool of NuStudio. Through it you will be able to model a hierarchy of regions as proposed by the HTM theory or simply select a node to see its details. A hierarchy is composed of regions and sensors: 
* Region: it is represented by a trapezium and the same must have at least one lower region or sensor to feed it
* Sensor: it is represented by a rectangle and its only role is feeding a region with inputs that are accepted by this, i.e. an fixed array composed by 0’s and 1’s. For this, it will collect input data from a file or a database. These data may be converted values (i.e. the array of 0’s and 1’s ready to be fed) or raw values (i.e. values as numbers, string, etc, which must be converted to array using a encoder).

## Tool Bar
(screenshot)
The essence of the tool bar is provide commands for you initialize the simulation of a neural network and follow its changes along the time. It also provides a slider bar which allows you see its previous state in a time _T_, _T-1_, etc. This way you can check if the columns that were predicted are active currently indeed, what synapses were created or removed since the last iterations, etc.

## Simulator
(screenshot)
When you initialize the simulation, this tool shows a 3D representation of the neural network. Using the mouse or keyboard you‘ll able to change camera position, hide or show a given kind of elements (cells, synapses, etc) and their states (active, inactive, etc), and still save your customized view for use it several times at future.

## Node Information
(screenshot)
This tool allows you see the details of a region or sensor when you click on it. In case of regions, these details usually include its statistics and a list of elements like columns, cells, etc, and their states and statistics. In case of sensors, these details include the original value of the input (i.e. the value that was converted by an encoder) and a list of bits and their states and statistics. Furthermore, when you select an element on list, its respective representation on 3D Simulation is highlighted (in blue color).

## Output
(screenshot)
This tool shows a report of the simulation as you interact along the time. It can be useful to you tuning your neural network, i.e. check what parameters produce better results of performance and accuracy, for example.
