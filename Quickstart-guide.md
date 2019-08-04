GUI's architectural pattern is [MVC](https://www.wikiwand.com/en/Model%E2%80%93view%E2%80%93controller)
- [Model](#model)
- [View](#view)
  - [PlotMainWindow](#plotmainwindow)
  - [ImgQueue](#imgqueue)
  - [ImgDisplaySetting](#imgdisplaysetting)
  - [ImgAnalysisSetting](#imganalysissetting)
  - [ResultWindow](#resultwindow)
  - [PromptWindow](#promptwindow)
  - [CameraSetting](#camerasetting)
  - [SLMSetting](#slmsetting)
- [Controller](#controller)

## Model
### Calculation  model
* Calculate atom number model
* Fitting cross line data

### Instrument model
* Camera model
* SLM model

### Workflow model
* Main thread
* Image queue thread
* Calculation thread
* Camera thread

## View
### PlotMainWindow
#### Description
It is the main platform for image display and processing analysis. Image preprocessing can be carried out through basic image operations, which can refer to [ImgDisplaySetting](#imgdisplaysetting). ROi and cross line can be added to collect the image of the area of interest and data on the cross line, so as to provide data for further data analysis.

#### Code snippet
**Note**: This is just a demonstration of the idea, no real details.
```python
plot_main_win = PlotMainWindow()

# img_data's type is ndarry, img_name type is string
img_dict = {"img_data": img_data, "img_name": img_name}

# invoke img_plot() with img_dict, plot image in pyqtgraph's ImageItem, set image name in QLabel
plot_main_win.img_plot(img_dict)

# add ROI, here is just for demo, not real detail
# roi_cbk_state is the state of ROI checkbox in ImgAnalysisSetting
# cs_cbk_state is the state of cross line checkbox in ImgAnalysisSetting
plot_main_win.add_roi(roi_cbk_state, cs_cbk_state)

# update_roi_range() is invoke by moving ROI, and put ROI data to queue for further analysis 
plot_main_win.update_roi_range()

# add cross line, note: cross line and ROI is exclusive
plot_main_win.add_cross_line(roi_cbk_state, cs_cbk_state)

# update_cross_section() is invoke by moving mouse, and put cross line data to queue for further analysis 
plot_main_win.update_cross_section()

# clear the image data and image name
plot_main_win.clear_win()
```
#### Note
This is the main module, where the data extraction is done. Neat functions will make the whole program more elegant. You can do a lot of image processing using the image processing functions that come with the [PyQtGraph](http://www.pyqtgraph.org/) framework without having to build wheels over and over again, which make your life easier.

### ImgQueue
#### Description
It is used to store the historical data of images for further data analysis. Different images can be selected for processing and analysis, which can refer to [PlotMainWindow](#plotmainwindow). 

#### Code snippet
```python
img_queue = ImgQueueWidget()

# start another thread to prevent the main thread "freeze" when load images into image queue.
# use queue to communicate within different threads.

# img_queue.plot_wins is a queue with plot window instances. 
# q is a Queue for save img_dict{"img_data": img_data, "img_name": img_name}

# In a word, using two queue, q is producer, img_queue.plot_wins is consumer, load img data in the thread t
t = thread_with_trace(target=run_img_queue, args=(img_queue.plot_wins, q))

# start the thread
t.start()

# kill the thread
t.kill()
t.join()

```
#### Note
When the camera is working, it is necessary to coordinate the **producer queue** and the **consumer queue**.Or use a better way to communicate between threads.

### ImgDisplaySetting
#### Description
It consists of basic image processing, including **background removal**, **image blurring**, **image threshold setting**. It also provides a selection of data sources, including loading from **disk** and **camera**.

#### Code snippet
```python
img_display_setting = ImgDisplaySetting()

# img_display_setting is a window with many checkboxs and radiobuttons.
# when you choose one, it will emit corresponding signal, here video_mode is the radiobutton, when camera is working,
# choose video_mode will change camera to video mode, change_camera_mode is the slot.
img_display_setting.video_mode.toggled.connect(lambda: change_camera_mode(img_display_setting.video_mode))

# changePfMax is the slot function of pfMax, it will maintain the global parameter pfMax
img_display_setting.pfMax.valueChanged.connect(img_display_setting.changePfMax)

```
#### Note
Reasonable design will make the hardware and software more harmonious. When writing code for the data source section, consider **the original camera mode** to make your program more robust. Maintaining **global variables** makes the later computation modules elegant.

### ImgAnalysisSetting
#### Description
It consists of a data selection module and a parameter setting module. The data selection module includes adding ROI and cross line in the main display window. The parameter module consists of the parameters needed to calculate the atomic number.

#### Code snippet

```python
img_analysis_setting = ImgAnalysisSetting()

# img_analysis_setting.roi is the checkbox
# plot_main_window.add_roi() is the slot function for add roi in main display window.
img_analysis_setting.roi.stateChanged.connect(
    lambda: plot_main_window.add_roi(img_analysis_setting.roi, self.img_analysis_setting.cross_line)
    )

# change_Detu is the slot function of Detu , it will maintain the global parameter Detu.
img_analysis_setting.Detu.valueChanged.connect(img_analysis_setting.change_Detu)

```

#### Note
In the image selection module, the state of ROI radiobutton will be sent to the corresponding slot function in the form of signal. In order to facilitate the connection between the signal and slot, the connection is made in the **main program**, also another slot function to **change the global variable** is connected with the same signal. The slot function for changing global variable can be removed if it is not needed later.

### ResultWindow
#### Description
Show the results of the calculation, which refers to the atom number in the ROI region.

#### Code snippet
```python
result_dock = ResultWidget()

# result_dock's main widget is just the QLabel, which can be changed.
result_dock.change_atom_num(OD)
```
#### Note
It is important to note that, for ease of processing, the processing results in the **calculation thread** will be displayed directly, which requires the display module to be changed into a variable that can be modified between threads. Here, the variable is changed into a **queue of length one**. Of course you can use simpler and more efficient methods.

### PromptWindow
#### Description
It can give running hints in the running process and help experimenters to conduct experiments better.

#### Code snippet

```python
prompt_dock = PromptWidget()

# redirect print statements to show a copy on "console"
# print_redirect() replace stdout that both prints and emits the text as a signal
sys.stdout = Helper.print_redirect()
sys.stdout.print_signal.connect(update_console)
```

#### Note
This is simple redirection. The program's default standard output window becomes prompt window.


### CameraSetting
#### Description
It can modify the basic camera parameters, including shutter time, gain, exposure time and so on.

#### Code snippet

```python
camera_setting = CameraSettingWidget()

# camera_setting's exposure_time is a QDoubleSpinBox instance, where you can change the value and emit it as a signal
# change_camera_params is a slot function that can restart a new camera producer thread with new exposure time
camera_setting.exposure_time.valueChanged.connect(
            lambda: change_camera_params("exposure time", camera_setting.exposure_time)
            )

```

#### Note
Different camera parameters will be different, need to refer to the specific manual provided by the manufacturer.

### SLMSetting
#### Description

#### Code snippet
```python

```

#### Note


## Controller
Controller refers to the driver of the corresponding hardware, which is mainly through importing the python driver provided by the corresponding hardware, or through calling the driver of different languages.