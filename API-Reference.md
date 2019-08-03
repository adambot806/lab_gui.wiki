- [Model](#model)
- [View](#view)
  - [PlotMainWindow](#plot-main-window)
  - [ImgQueue](#image-queue)
  - [ImgDisplaySetting](#image-display-setting)
  - [ImgAnalysisSetting](#image-analysis-setting)
  - [ResultWindow](#result-window)
  - [PropmtWindow](#propmt-window)
  - [CameraSetting](#camera-setting)
  - [SLMSetting](#slm-setting)
- [Control](#control)

## Model
### Calculation  model
...

### Instrument model
...

### Workflow model
#### Main thread

#### Image queue thread

#### Calculation thread

#### Camera thread

## View
### PlotMainWindow
#### Description
It is the main platform for image display and processing analysis. Image preprocessing can be carried out through basic image operations, which can refer to [ImgDisplaySetting](#plot-main-window). ROi and cross line can be added to collect the image of the area of interest and data on the cross line, so as to provide data for further data analysis.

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

### ImgQueue
#### Description
It is used to store the historical data of images for further data analysis. Different images can be selected for processing and analysis, which can refer to [PlotMainWindow](#plot-main-window). 

#### Code snippet
```python
img_queue = ImgQueue()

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
### ImgDisplaySetting
#### Description

#### Code snippet

#### Note

### ImgAnalysisSetting
#### Description

#### Code snippet

#### Note

### ResultWindow
#### Description
Show the results of the calculation, which refers to the atomic number in the ROI region.

#### Code snippet
```python
result_dock = ResultWidget()
# result_dock's main widget is just the QLabel, which can be changed.
result_dock.change_atom_num(OD)
```
#### Note
It is important to note that, for ease of processing, the processing results in the **calculation thread** will be displayed directly, which requires the display module to be changed into a variable that can be modified between threads. Here, the variable is changed into a **queue of length one**. Of course you can use simpler and more efficient methods.

### PropmtWindow
#### Description
It can give running hints in the running process and help experimenters to conduct experiments better.

#### Code snippet
```python
propmt_dock = PropmtWindow()

```
#### Note

## Control
