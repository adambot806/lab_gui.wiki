![](https://github.com/LingFengZhang24/lab_gui/blob/0cc07c475ce27b3ae3bb7b09f2e82f9422cf1999/UALab.png)
# What is UALab?
**UALab**(*Ultracold Atom Laboratory*) is a open source software developed by undergraduate and graduate students of **SCNU**(*South China Normal University*), the purpose of the software is to assist experimenters with hardware manipulation and data acquisition and analysis in the ultracold atom laboratory.
![](https://github.com/LingFengZhang24/lab_gui/blob/master/softwareLayout.png)
# Sofware framework
The framework of the software is based on the **MVC**(Model-View-Control).
## MODEL
The **Pyqt5** framework based on signal and slot can coordinate the processing of input and output events.In order to ensure the running speed of the software, the acquisition of data flow, display of data flow, calculation and analysis of data flow and modification of parameters will be realized by multithreading in the running process of the software.

## VIEW
### Command prompt output window
Output the prompt during software is running.

### Result output window
Output atom number of ROI.

### Image history queue
Store images in the process of hardware trigger or software trigger. Images can be selected for further image processing in the main display window.

### Main display window
ROI selection of images, cross line data fitting analysis.

### Display Settings window
Provide the corresponding operation to set the image data source of the main display window and the basic processing of image display. Basic operations include removing background noise, image gray value threshold.

### Image analysis setting window
It mainly realizes the data selection of the calculation module and the corresponding parameter setting in the calculation process. Data selection by adding ROI and cross line.

### Camera Settings window
Basic camera setting parameters.

## CONTRIAL
Control refers to the driver of the corresponding hardware, which is mainly through importing the python driver provided by the corresponding hardware, or through calling the driver of different languages.

## WORKING FLOW
### Camera offline mode
Software will load the default parameters and global variables in the process of start, choose **data directory** to load history data into the memory. Then you can select image from the **Image History Queue**, pay attention to ROI and cross line should be **separate** analysis, add ROI box and then click the **calAtom** checkbox, ROI will be calculated and get the corresponding atom number, add cross line and then click the **fitting** checkbox can obtain corresponding fitting crosse line. After analysis, you can choose to save the images on the Image History Queue or clear the images.

### Camera working mode
During the software startup process, software will load the default parameters and global variables in the process of start. Choose the data source as **camera**, and select the data acquisition mode as **video mode**, which is suitable for the modulation of camera parameters. Adjust the camera to the optimal experimental state by modifying the parameters of the **Camera Setting Window**, note that video stream data only displays in the main display window. when adjustment is finished, choose the camera mode as **hardware trigger** or **software trigger** mode. hardware trigger need for an external control signal, and software trigger need through the manipulation of the keyboard or mouse events. images will be displayed in the **Image History Queue**, when the acquired images meet the demand of experiments, you can select image to display in the main window, by adding the **ROI** or **cross line** for the corresponding data analysis, finally you can save the image.



