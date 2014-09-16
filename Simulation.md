This chapter will provide a brief explanation on how use the main features of NuStudio. For this, you will be oriented on how open a project and check its details interactively.

## Open an example

In the last chapter, you had an overview of the main features of NuPIC. However, for you have a better idea of how these tools will help you, nothing is better than you try an example. 

Before this, you should first run NuStudio by type this in your shell:

    nustudio

You will see a splash screen introducing NuStudio and then a small window with 3 options: 

![Start Form](https://github.com/DavidRagazzi/nupic.studio/blob/master/doc/start_form.png)

Click on the **Open Project** button and choose the “Squares” project in the file list. 

The first thing that you note is the architecture of this example, which is composed of a main region called “Top Region” and 2 lower sensors connected to it: “Left Sensor” and “Right Sensor”. 

Just click on “Top Region” with right mouse-button and then on **Properties** menu. In the window that follows, you’ll be able to see and even change the parameters of this region. These parameters include the architecture of this region as well as spatial and temporal properties of this.

Now do the same with any sensor. The parameters of the sensor include the size of the output (i.e. the array returned by this sensor), the source of the data (i.e. if the sensor will get data of a file or database field) and the format of the data (i.e. if it’s an array already converted or raw data to be converted to an encoder). In this example, the data already are converted. However if you want that a sensor handles natural values like numbers or string, you can select **Raw** option button on **Input Type** frame and specify an encoder for your data.

## Start!

Start the simulation of this example clicking on **Initialize** button which is first button in the tool bar. The first thing that you’ll see is the representation in 3D of the neural network. All elements (cells, sensor bits, etc) are currently in _gray_ simply because the network still didn’t interact along time and so couldn’t update its state. So click on **Step** button also located on tool bar to update the network. Do this until you see some objects in _yellow_ and _green_. 

You should be thinking: “What do mean these spheres, losangles and lines in different colours?”

Well, first you have to understand what means each geometric element. The figure bellow gives a brief description of all elements:

![Elements](https://github.com/DavidRagazzi/nupic.studio/blob/master/doc/elements.png)

Now, let’s understand these colors. 

In NuStudio, the color scheme follows a logic sequence in order to help the you to understand what’s going on without the need of appeal to a legend constantly. Bellow the meaning of each color:
* _Gray_: elements in this color usually are inactive or simply don’t need a contrast with other elements.
* _Yellow_:  this showy color is used for represent elements that are active (in case of cells, segments, and sensor bits) or connected (in case of synapses).
* _Green_: In physics, _green_ is the natural transition to _yellow_. In our case, it is used for represent those elements that are predicted but that could become active in next time (_T+1_).

Now it is easier look the figure bellow and understand it:

![Simulation](https://github.com/DavidRagazzi/nupic.studio/blob/master/doc/simulator_tool.png)

The elements in _yellow_ are all those currently active due the current input, i.e. one square composed by 4 bits and its mirror representation. As the network learned that the next input is the representation of the same squares but close each aonther, it put all elements that represent the future representation in _green_, i.e. as predicted elements.

So if you want know if an element that is currently active was predicted indeed, just slide back the step bar one time (i.e. _T-1_) and check if the same element that was _yellow_ is now _green_.

## Camera

For change the camera position, use these commands:

* _Left Mouse-Button_: when you press this button you are able to rotate the camera to any angle that you want.
* Mouse-Wheel: roll this button for zoom in or zoom out.
* _Control Key + Left Mouse-Button_: use this for pan the scene.
* _Right Mouse-Button_: this will open a context menu with very useful options.

For makes the camera back to original position, just open the context menu with the right mouse-button, and click on **Camera > Default** menu.

## Customized Views

In order to help you to focus on that really matters at a given moment, NuStudio provides pre-defined and customized views that hide or show elements that obey certain conditions. For example, if you wish only see inputs are currently active and predicted, just open the context menu and click on **View > Sensor Bits** menu. If you wish see only distal segments and synapses, learning cells, and any other elements related to temporal activation just click on **View > Temporal Activation** menu. 

You can create your own views for future use. For this, open the context menu, show or hide any kind of element using the **Show** menu and then click on **View > Save this view** menu and give a name for it. Once saved, it will appear in the views list together with the other pre-defined views.

## Statistics and Other Information

As a neural network is simulated, NuStudio calculates very useful statistics which help you to analyze if the current parameters tuning are providing good performance and accuracy or not. 

The output panel, for example, provides a report indicating the time and accuracy calculated for each step and a summary of these statistics which is shown only in the end of the simulation. 

On the other hand, the node information panel provides detailed information for each element. For example, select the “Top Region” and then click on **Node Information** tool. You’ll see statistics about this region and also a tab called **Columns**. When you click on this tab, you’ll see a list of all columns of this region. Each column has statistics fields such as **Activation Rate** and **Prediction Rate** like explained bellow:

* _Activation Rate (%)_: indicates how long this column has been active. This is very useful for check if the overall boosting is working or not, for example. It’s calculated by divide the total of times that this columns got active over total of time steps.
* _Prediction Rate (%)_: indicates how accurate are the predictions involving this column. This is very useful for check if the temporal parameters are well tuned or not, for example. It’s calculated by divide the total of times that this columns was predicted over total of time that it really become active.
 
Now pick some column where **IsActive** field is true. When you do this, the 3D representation of its proximal segment becomes _blue_ (which means “selected”) and tabs with information about this column are shown. This will work recursively for cells, segments and synapses.

### Prev: [Overview](Overview) Next: [Projects](Projects)