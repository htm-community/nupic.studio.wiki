This chapter will provide a brief description of how a project is organized. For this, you will be oriented on how create a project and check its internal details.

## Creating your first project!

For create a new project just click on **File > New Project** menu. Note that NuStudio provides an tiny project only with a region with naturally is called “Top Region”. If you try simulate the neural network, NuStudio will emit an error simply because your neural network has no child element (i.e. a region or sensor) to fed it. So we need add a child element to “Top Region”.

We will create a very simple network with only a region and a sensor feeding it. Thus just click on “Top Region” with the right mouse-button. In the context menu that is given to you, just click on “Add new sensor here”.

Now save your new project. Just click on **File > Save Project** menu and specify a name and location for it. You project will be a file with `.nuproj` extension.

So.. What is the next step? Well, we need set the parameters for each one of two nodes.

## Setting a Region

For set the region just click on it with right mouse-button and click on **Properties** menu in the context menu that is given to you. Now you can set the architecture and also spatial and temporal parameters of this region. As we detail the parameters for a region would leave this tutorial too big, we strongly advise you to check the “tool tip” for each text field, i.e. that yellow rectangle that is shown when you move the mouse over a control or then check some examples provided with NuStudio and the [NuPIC wiki](https://github.com/numenta/nupic/wiki) to get better idea of the best parameter values for your region.

## Setting a Sensor

For set the sensor follow the same steps that you do to set the region. Now specify if the inputs will come from a single file or from a database. If from a file click on **File** option and on the **Browse File** button and the pick your file. If from a database, click on Database option and specify the connection string, the database, and finaly the databafield of the table.

Set a sensor is not difficult but requires a previous knowledge of how the inputs are organized as well as encoders are integrated to a sensor.

The sequence logic for you understand the role of a sensor is remember that any input fed to a HTM region should be a fixed array composed of 0's and 1's. This said, a sensor has two kinds of data that it can receive and re-send to a region:

* _Converted_: it is a fixed array of 0's and 1's ready for be fed into a region. The sensor receives this array and re-send it without any handling.
* _Raw_: is a natural value, i.e. a integer, scalar, or string value that need be converted to an array of 0's and 1's. This convertion is performed by a _encoder_.

So set the type of data just click either on **Converted** or **Raw** option. If you choose **Raw** option, you _must_ specify the file containing your encoder. An encoder is a Python file that contain two functions:

* _EncodeToArray(rawData)_: This function should basically receive a natural value and returns an array of 0's and 1's.
* _DecodeFromArray(arrayData)_: This function should basically receive an array and return the original natural value.

During the simulation, NuStudio will open the specified encoder file and import these 2 functions. Firts it will pass the natural value that it received from the file or database that you specified to _EncodeToArray(rawData)_ function and then fed the parent region with the array returned by this function. Then after the region computes this and other inputs, NuStudio will pass the output array (i.e. the prediction) returned by the region and pass it to _DecodeFromArray(arrayData)_ function. For you visualize the current and the predicted natural values just click on a sensor in the **Node Selector** tool to see its details. You will see something like this:

![Encoded and Decoded Values](https://github.com/DavidRagazzi/nupic.studio/blob/master/doc/encoded_values.png)

Before we finalize, you should know how raw and converted data shoud be organized in a file or database table.

In the case of a single file, natural values should be separated by a break line:

```
20
23
19
17
```

while converted arrays also should  be separated by a break line but grouped respecting its height and width. So if we have a sensor with _width = 6_ and _height = 4_, the file content should be something like:

```
110000
000000
000000
000000

000000
011000
000000
000000

000000
000000
000110
000000
```

In case of the data source be a database table, every input should be in single register in the table that you specified. For converted data, you should use _string-type_ datafield.

### Prev: [Simulation](Simulation)