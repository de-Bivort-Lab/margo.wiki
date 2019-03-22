### Contents

1. [Tutorial Overview](#tutorial-overview)
2. [Setting Video Input](#setting-video-input)
3. [Detect ROIs](#detect-rois)
4. [Manually Edit ROIs (optional)](#manually-edit-rois-optional)
4. [Initialize Background Reference](#initialize-background-reference)
5. [Sample Tracking](#sample-tracking)
6. [Setting mm unit conversion (optional)](#set-mm-unit-conversion-optional)
7. [Set Experiment Options](#set-experiment-options)
8. [Start Tracking](#start-tracking)

## Tutorial Overview

This tutorial will use the following sample video to demonstrate basic setup, parameter tweaking, and some of MARGO's utilities for a simple tracking experiment:

 ```
 ./margo/examples/sample_videos/singletrack_48arena_high_contrast.mp4
 ```

 ## Quickstart reference

 The workflow in MARGO will generally work top to bottom through the GUI. The controls will be progressively enabled to enforce the correct workflow. Refer to the image below at any time as a quick reminder of the mandatory GUI workflow.

<figure style="text-align: center">
    <img src="images/quickstart/quick_start_guide.png" style="width: 95%"/>
    <figcaption class="center_cap" style="text-align: center">
    </figcaption>
</figure>

 ## Setting video input

 For this tutorial we will use sample video file provided with MARGO. See [video inputs](https://github.com/de-Bivort-Lab/margo/wiki/Introduction#select-video-input) for additional details on initializing a *camera* or *video file* input.

<p>
 1. MARGO defaults the video input source to camera. Switch the image input source to <i>video</i>
 </p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/video_input.png">
    <br/>
    <br/>
</figure>

<p>
 2. Click <i>select files</i> and browse to the sample video provided
 </p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/video_panel.png">
    <br/>     <br/> </figure>

<p>
3. Preview the video file by clicking <i>Start Preview</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/basic_tracking_sample.gif">
    <br/>     <br/> </figure>

## Detect ROIs

In this section we will divide the video into regions of interest (ROIs) for MARGO to track. MARGO conducts tracking separately for each ROI. The goal is to assign each arena to a separate ROI so that MARGO can maintain the identity of each fly during tracking by identifying which ROI it occupies. We can define a grid of ROIs manually (as demonstrated below) or automatically detect ROIs with image segregation. See [ROI detection](https://github.com/de-Bivort-Lab/margo/wiki/Setup-Details#roi-detection) for additional details on ROI detection modes and parameters.

**Grid ROI detection**

<p>
1. Initiate ROI detection by clicking <i>Detect ROIs</i>
<br/>  
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_detect_rois.png">
    <br/>     <br/> </figure>

<p>
2. Click and drag a rectangle in the preview window to place a new ROI grid
<br/>
</p>

<p>
3. Edit the number of rows and columns to match the dimensions of the arenas (6 x 8)
<br/> 
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/edit_roi_rows.png">
    <br/>     <br/> </figure>

<p>
4. If necessary, adjust the positions of the individual grid corners (lower left corner of the grid is adjusted in the example below)
<br/><br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/grid_roi_detection.gif">
    <br/>     <br/> </figure>

<p>
5. At this point we could place additional grids by selecting the (+) control button, but a single grid will work for this example. Click *Accept* to confirm the location of ROIs.
<br/><br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_accept_rois.png">
    <br/>     <br/> </figure>

## Manually edit ROIs (optional)

Through the manual ROI editing option, we can add and remove ROIs. Inspection of the sample video shows that the flies in ROIs #28 and #35 never move over the duration of the video (these will be numbered once we access the ROI editor). To remove these ROIs from the tracking:

<p style="text-align: left">
1. Open the menual ROI editing utility by selecting <i>Options</i> > <i>edit ROIs</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/select_edit_rois.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. Right click on the target ROIs to remove them. Press the <i>Enter</i> key when finished to close ROI editing.
</p>

<figure style="text-align: left;">
    <img src="images/setup_tutorial/roi_editing.gif">
    <br/>     <br/> </figure>

## Initialize Background Reference

MARGO isolates moving objects by removing the static background. The goal of this section is two-fold: 1) initialize an image of the background, which should ideally look something like the arenas with no flies and 2) ensure that the tracking threshold and the minimum/maximum blob area work are adjusted for good tracking. See [background referencing](https://github.com/de-Bivort-Lab/margo/wiki/Setup-Details#background-referencing) and [tracking parameters](https://github.com/de-Bivort-Lab/margo/wiki/Options-and-Parameters#tracking-parameters) for additional details. To initialize a background reference:

<p style="text-align: left">
    1. Initialize background referencing by clicking <i>Initialize Reference</i>
</p>

<figure style="text-align: left;">
    <img src="images/setup_tutorial/click_initialize_ref.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. By default, the image preview will show the current background reference image as it develops. Switch the display mode to <i>threshold</i> to view the thresholded background subtraction image. Keep in mind that we can refer back to the display menu to switch between views at any time.
</p>

<figure style="text-align: left;">
    <img src="images/setup_tutorial/switch_display_thresh.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. By default, the tracking threshold will attempt to automatically adjust to an initial value (in this case 32 on a scale 0-255) Adjust the <i>Tracking Threshold</i> slider until a small amount background pixel noise remains. The goal here is to allow the fly blobs to be as large as possible by reducing the threshold, without reducing it so much that background noise interferes with tracking. Set the threshold value to <b>3</b> for an example of bad thresholding (the tracking should break down at this point). Gradually increase the threshold to <b>18</b> to watch the foreground separation improve.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/adjust_tracking_threshold.gif">
    <br/>     <br/> </figure>

<p style="text-align: left">
4. (optional) Minimum and maximum blob area define the bounds for how small/large tracked objects can be. The default minimum maximum blob area (5 and 150) work well for this sample. Looking closely, we can see that a small amount of blobs from background pixel noise remain with the threshold set to 18. This noise is ignored by the tracking because the noise blobs are below the minimum allowed blob area. Try temporarily adjusting the minimum blob size to 1 for an example of the bounds being set too permissively (tracking should start to pick up background noise). Reset the minimum area to 5 and adjust the maximum to 20 for an example of the bounds being set too exclusively (tracking should should stop following flies). Reset the bounds to 5 and 150 to re-establish tracking.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/min_max_blob_examples.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
5. (optional) Select <i>View</i> > <i>trace ID numbers</i> to visualize object identity assignment in real time and use the <i>Display</i> menu to view to inspect the background reference image as it develops.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/centroid_numbers.gif">
    <br/>     <br/> </figure>

<p style="text-align: left">
5. Accept the background reference image by clicking <i>Accept</i> next to the tracking threshold slider
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/accept_tracking_threshold.png">
    <br/>     <br/> </figure>

## Sample Tracking

MARGO collects a sample of the number of above threshold pixels during "clean" tracking prior to recording to serve as a basis for comparison later. If the distribution of above threshold pixels substantially deviates from this sample during recording, the background reference is automatically reacquired to ensure the quality of tracking. The goal of this section is acquire this sample and visually inspect the tracking to ensure that it is representative of clean tracking. See [noise profiling](https://github.com/de-Bivort-Lab/margo/wiki/Setup-Details#noise-profiling) for additional details on disabling or adjusting noise sampling. To sample the tracking:

<p style="text-align: left">
1. Initialize the above threshold pixel distribution sampling by clicking <i>Sample Tracking</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_sample_tracking.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. The display mode will automatically switch to show the thresholded tracking image. Watch the tracking to ensure that it is representative of good tracking (i.e. object blobs are clearly visible and background noise is not tracked). If necessary, repeat the background inititialization or adjust the tracking parameters until satisfied with the tracking. By default the thresholded background subtraction image is sampled across 100 frames. Once the sampling is complete, the <i>Experiment</i> control panel will be enabled.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/sample_tracking.gif">
    <br/>     <br/> </figure>

## Set mm unit conversion (optional)

By default MARGO will measure distances in pixels. By measuring the pixel length of an object with a known length in mm, we can create a mm per pixel unit conversion factor.

<p style="text-align: left">
1. Open the <i>distance scale</i> utility under the <i>Options</i> menu
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/select_distance_options.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. In the distance scale dialog, set the <i>target size</i> parameter to the diameter of one of the arenas (28mm) and click <i>Draw new line</i> to initialize the measurement.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/draw_new_line.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. Click and drag in the preview window along the diameter of an arena to place a new line. Adjust the line end points if necessary.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/roi_measurement.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
4. Close the <i>distance scale</i> utility to accept the measurement. Setting the unit conversion will automatically convert distance parameters from pixels to mm and area parameters from pixels<sup>2</sup> to mm<sup>2</sup> (e.g. blob min/max area should change from 5/150 pixels<sup>2</sup> to ~0.65/12mm<sup>2</sup>).
</p>

## Set experiment options

The goal of this section is to set some meta data for the experiment and assign labels to each ROI. The *Experiment* UI panel also includes options to adjust the duration of the experiment and background referencing parameters, but the default parameter values should work fine for this tutorial. See [experiment settings](https://github.com/de-Bivort-Lab/margo/wiki/Setup-Details#experiment-settings) for additional details.

<p style="text-align: left">
1. Set labels for the ROIs information by clicking <i>Enter Labels</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_enter_labels.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. Label the sex of the flies in the first half of the ROIs as <i>female</i> by changing "ROI End" to 24. Clicking onto the second row will autopopulate labels for the remaining ROIs. Then label remaining ROIs as <i>male</i>. Click <i>Accept Label</i> to confirm the labels and exit.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/labels_utility.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. Set the save directory by clicking <i>Select Save Location</i>.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_save_path.png">
    <br/>     <br/> </figure>

## Save configuration preset (optional)

At any point, we can save the GUI configuration to file be loaded in at a later time. Saving configurations is particularly useful when conducting multiple experiments of a similar type. Configuration presets **save**:

- Parameter settings
- Hardware settings
- Experiment meta data

Due to need for precise measurements of the following items in every experiment, presets **do not save**:

- ROI positions
- Background reference images
- Noise sampling

To save a new preset:

<p style="text-align: left">
1. Select <i>File</i> > <i>save new preset</i>.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/save_new_preset.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. Save the new preset to the default MARGO profiles for easy access later.
<br/>
</p>

```
./margo/profiles/setup_tutorial.mat
```


## Start tracking

MARGO is ready to begin tracking with the basic setup configured. Any of the above steps can be repeated and additional parameters can be configured to optimize MARGO to your experiment. To initiate tracking:

<p style="text-align: left">
1. Click the play button to initiate tracking.
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/expmt_control_panel.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. (optional) Tracking can be canceled at any time, either to end tracking prior to the end of the video/experiment duration or to return to the experiment configuration. For the purposes of this tutorial, let's assume that we made a mistake in labeling the flies and want to go back and fix the mistake (some GUI utilities, including the labeling utility, are disabled during tracking). Click the stop button to stop tracking.
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_stop_expmt.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. (optional) Select <i>Delete</i> when prompted to save or delete the data. Opting to delete the data will delete the raw data collected up to that point and restore the GUI to its state just prior to tracking. With the <i>Enter Labels</i> option re-enabled, we can correct the mistake and restart tracking.Opting to <i>Save</i> the data would save all the raw data up to that point and conclude tracking, at which point the GUI would re-initialize to its default state for the next tracking session.
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_delete_data.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
4. Wait for tracking to complete (restart tracking with the play button if you completed steps 2-3). Preview window display mode and tracking parameters can be adjusted in during tracking. Tracking can be terminated early by selecting the stop button, at which point the tracking data can be saved or deleted.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/start_tracking.gif">
    <br/>     <br/> </figure>

<p style="text-align: left">
5. (optional) Once tracking is complete, MARGO will prompt us to preview the raw centroid traces. Select <i>OK</i> to launch the trace browser window. 
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_plot_traces.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
6. (optional) Preview raw trace data in the trace browser. Cycle through ROIs using the <i><<</i> and <i>>></i> buttons or manually enter an ROI number in the box at the top of each plot. The raw speed traces for the corresponding ROIs are displayed below each plot. Cycle through frames using the slider bar under each speed trace plot.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/plot_trace_gui.png">
    <br/>     <br/> </figure>

## Data Output Tutorials

The Basic Tracking protocol outputs raw data for centroids coordinates, time stamps, frames dropped for each trace to binary data files (.bin) by default (see [output options](https://github.com/de-Bivort-Lab/margo/wiki/Options-and-Parameters#output-options) for outputting additional raw data types) and a custom *ExperimentData* object containing experiment meta data to a matlab data file (.mat). The primary aim of this section is to demonstrate the basics of accessing and manipulating MARGO's data outputs. We will accomplish this by doing a walkthrough of three example tasks:

1. Converting the raw time data from interframe interval format to time elapsed
2. Generating new raw data for speed from centroid coordinates and time data
3. Calculating average speed of each sex over the duration of the experiment

### Converting interframe interval to time elapsed

In addition to containing experiment meta data, the *ExperimentData* object also contains file path references to the raw binary data and methods for accessing the raw data in a conveniently. See [ExperimentData](https://github.com/de-Bivort-Lab/margo/wiki/Data-Outputs#the-experimentdata-object-expmt) for additional details. Let's start by loading the *ExperimentData* into the MATLAB workspace and using it to access the raw time data. 

<p style="text-align: left">
1. Browse to the save directory chosen during setup, and the new autogenerated save directory (see below). MARGO autogenerates a unique labeling string for each tracking experiment with the following:
<br/>
</p>

- a time stamp from the start of tracking in MM-DD-YYYY-hh-mm-ss format
- the name of the experiment protocol (e.g. Basic Tracking) 
- the first row of label data

Using this labeling string MARGO generates a directory with the following structure:

```
user_selected_save_directory
|
└── autogenerated_parent_directory
    |   ExperimentData.mat
    |
    └── autogenerated_raw_data_directory
            centroid.bin
            dropped_frames.bin
            time.bin
```

In this particular case, on this machine the directory has the structure/naming shown below, but is dependent on the save directory chosen, the time of the experiment, and the configuration of the labels:

```
./margo_data
|
└── 03-22-2019-13-13-41__Basic_Tracking_CantonS_F_23C_1-46_Day1
    |   03-22-2019-13-13-41__Basic_Tracking_CantonS_F_23C_1-46_Day1.mat
    |
    └── raw_data
            03-22-2019-13-13-41__centroid.bin
            03-22-2019-13-13-41__dropped_frames.bin
            03-22-2019-13-13-41__time.bin
```

<p style="text-align: left">
2. Open the file ExperimentData file ( <code>03-22-2019-13-13-41__Basic_Tracking_CantonS_F_23C_1-46_Day1.mat</code> in the example above) in MATLAB. This should appear in the MATLAB workspace as <i>expmt</i>.
<br/>
</p>

<p style="text-align: left">
3. References to the binary raw data files are coordinated through two additional custom classes: <i>RawDataField</i> and <i>RawDataMap</i>. The <i>RawDataField</i> contains meta data and methods for attaching, resetting, and detaching the <i>RawDataMap</i> (this will be explained shortly). The <i>RawDataMap</i> contains methods for directly reading from the raw data file. Inspect the time <i>RawDataMap</i> by executing <code>expmt.data.time</code> in the MATLAB command line:
<br/>
</p>

```
>> expmt.data.time

ans = 

  2710×1 RawDataField array with properties:

          raw: [2710×1 RawDataMap]
         path: 'C:/Users/deBivortLab/Documents/MATLAB/margo_data/...
          fID: 4
          dim: [2710 1]
    precision: 'single'
```

The output of the time *RawDataField* contains important meta data about the raw time data file, that tells the *RawDataMap* how to read data from the file:

- path - complete file path
- fID - a pointer to the file
- dim - the dimensions of the data contained in the file (num_frames x 1)
- precision - the format of the data (single floating point precision)

Most importantly, the raw property contains the *RawDataMap* itself. 

<p style="text-align: left">
4. (optional) The dimensions listed in the preview of this <code>[2710×1 RawDataMap]</code> indicate that the reference to the raw data file is in tact and is accurately initialized, meaning that the <i>RawDataMap</i> is "attached". We can also verify that the map is accurate attached with the following command: 
<br/>
</p>

```
>> isattached(expmt.data.time)

ans =

  logical

   1
```

<p style="text-align: left">
5. (optional) For practice, try "detaching" the <i>RawDataMap</i> with the command below and inspect the output. This will close the reference to the raw data file, causing the raw property read <code>[0×1 RawDataMap]</code>.
<br/>
</p>

```
>> detach(expmt.data.time)

ans = 

  2710×1 RawDataField array with properties:

          raw: [0×1 RawDataMap]
         path: 'C:/Users/deBivortLab/Documents/MATLAB/margo_data/...
          fID: 4
          dim: [2710 1]
    precision: 'single'
```

Detaching is particularly useful for clearing system memory that gradually becomes tied up as data is read from the file. To quickly free up the data in memory and reopen the file to continue reading, we can detach and re-attach the data with the following command:

```matlab
% automatically detach and then re-attach the data file
reset(expmt.data.time)
```

<p style="text-align: left">
6. We can index directly into the <i>RawDataMap</i> like an array. To consistently record high precision time stamps, MARGO records outputs time data as the interframe interval in seconds (i.e. the time elapsed between the previous frame and the current frame). Read all the data from the file and store it into a tempory variable the following command:
<br/>
</p>

```matlab
% read all the raw time data from file
interframe_interval = expmt.data.time.raw();
```

Specifying no index tells the *RawDataMap* to return the data in its native dimensions (2710 x 1). We could also return a subset of the elements by indexing into the map like any MATLAB array. For example, `expmt.data.time.raw(1:10)` returns the first ten time stamps. The use of parentheses in the above assignments is important as it tells the *RawDataMap* that this is an indexing operation. Dropping the parentheses would assign the handle to the *RawDataMap* object to our variable instead of the raw data itself.

<p style="text-align: left">
7. Convert the format of the time stamps from interframe interval (sec) to time elapsed (sec) by calculating the cumulative sum:
<br/>
</p>

```matlab
% convert timestamps from ifi to time elapsed
t_elapsed = cumsum(interframe_interval);
```

### Generate raw speed data

The goal of this section is to cover some examples of getting additional raw data types, either by creating them in post processing or flagging them as additional outputs. To demonstrate, we will use three different methods to generate raw (i.e. frame-to-frame, per-animal) speed data:

1. Calculate manually from centroid coordinates and time data
2. Automatically from the command line
3. Automatically from *output* options menu in the GUI

#### Calculate manually

To calculate the speed of each animal in each frame, we need to compute the distance traveled each frame and the time elapsed between each frame. We can skip the latter part since we stored it as `interframe_interval` in the example above. To calculate the distance traveled each frame:

<p style="text-align: left">
1. Read the all centroid data from the raw data file in its native dimensions and store it in a temporary variable:
<br/>
</p>

```matlab
% read all centroid data from file
centroids = expmt.data.centroid.raw();
```

Because we specified no indices in the above command, all the centroid data will be read and will be output in its native dimensions (i.e. M x 2 x N), where the first dimension M = number of frames, the second dimension contains the X and Y coordinates respectively, and the third dimension N = number of traces.

<p style="text-align: left">
2. Calculate the frame-to-frame difference in X and Y coordinates for each trace. The change in position for the first frame cannot be known, so we assign the first frame as NaN for each animal:
<br/>
</p>

```matlab
% calculate the change in x and pad the first frame with NaNs
dx = squeeze(diff(centroids(:,1,:)));
dx = [NaN(1,size(dx,2)); dx];

% calculate the change in y and pad the first frame with NaNs
dy = squeeze(diff(centroids(:,2,:)));
dy = [NaN(1,size(dy,2)); dy];
```

The call to `squeeze` compresses the dimensions of output from `[2710 x 1 x 46]` to `[2710 x 46]`.

<p style="text-align: left">
3. Complete the speed calculation by calculating the distance traveled each frame and dividing each column (i.e. each individual distance trace) by the interframe interval:
<br/>
</p>

```matlab
    % calculate the change in x and pad the first frame with NaNs
    distance = sqrt(dx.^2 + dy.^2);
    speed = distance ./ repmat(interframe_interval, 1, size(dx,2));
```

#### Create speed file from command line

The above example demonstrates some of the basics of the format of the raw data and how to manipulate it. We can automatically generate a new binary raw data file from the command line with using the *ExperimentData* object and MARGO's `autoDataProcess()` function. See [running analysis](https://github.com/de-Bivort-Lab/margo/wiki/Data-Outputs#running-analysis) for additional details.

<p style="text-align: left">
1. Inspect the <i>ExperimentData</i> post-processing options with the following command:
<br/>
</p>

```
>> expmt.meta.options

ans = 

  struct with fields:

       disable: 1
    handedness: 0
         bouts: 0
     bootstrap: 0
       regress: 0
         slide: 0
    areathresh: 0
          save: 1
           raw: {}
```

The fields above contain a variety of post-processing options set from the *output* options menu in the GUI which we can also assign manually from the command line. In particular, the "raw" field takes a cell array of strings of the names of features to generate new raw data files for. Because the list is currently empty, nothing features are flagged. The following features can have raw data files generated in post processing:

- speed - the speed of each animal per frame
- direction - heading direction of each animal per frame (-π to π, relative to positive x-axis)
- radius - normalized radial position (0-1) of each animal within their ROI (i.e. radial polar coordinate)
- theta - angular position of each animal within their ROI (i.e. angular polar coordinate)

<p style="text-align: left">
2. Add speed to the list of raw data files to generate by editing the post-processing options:
<br/>
</p>

```matlab
% assign speed to raw data file generation list
expmt.meta.options.raw = {'speed'};
```

<p style="text-align: left">
3. Create the new raw data file by executing:
<br/>
</p>

```matlab
% generate the new speed file
expmt = autoDataProcess(expmt);
```
This will produce the following notification "generating new speed raw data file" and will open a waitbar showing the progress of the post-processing.


<figure style="text-align: left">
    <img src="images/setup_tutorial/processing_waitbar.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
4. Inspect the new data field in the command line:
<br/>
</p>

```
>> expmt.data.speed

ans = 

  2710×46 RawDataField array with properties:

          raw: [2710×46 RawDataMap]
         path: 'C:/Users/deBivortLab/Documents/MATLAB/margo_data/...
          fID: 3
          dim: [2710 46]
    precision: 'single'
```

The raw data folder for the experiment now contains new raw data file:

```
./raw_data/03-22-2019-13-13-41__speed.bin
```

#### Create speed file from the GUI

The above example showed how to generate a raw speed data file from the command line. We can accomplish the same task prior to recording through the *output* options menu of the GUI.

<p style="text-align: left">
1. Select <i>Options</i> > <i>output</i>:
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/select_output_options.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. By default, post-processing is disabled. Uncheck <i>disable</i> in the post-processing panel to enable automatic post-processing of the data after recording:
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_disable_postprocessing.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. Check <i>Speed</i> under Centroid Trace Features to flag the speed raw data file to be automatically generated in post processing from centroid and time data:
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_speed_postprocessing.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
4. (optional) Speed and other trace/blob features can also flagged to be output in real-time, removing the need to generate a speed data file in post-processing:
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_speed_realtime.png">
    <br/>     <br/> </figure>

### Calculating average speed of each sex

Using the label meta data assigned during experiment setup, we can calculate metrics from the data separated by experimental category:

<p style="text-align: left">
1. Read the raw data from file and store it in a temporary variable:
<br/>
</p>

```matlab
% get raw speed data
speed = expmt.data.speed.raw();
```

<p style="text-align: left">
2. Inspect the label meta data by querying it in the command line. Meta data for the first five ROIs are shown below:
<br/>
</p>

```
>> expmt.meta.labels_table

ans =

  46×4 table

     Strain      Sex    ID    Day
    _________    ___    __    ___

    'CantonS'    'F'     1     1 
    'CantonS'    'F'     2     1 
    'CantonS'    'F'     3     1 
    'CantonS'    'F'     4     1 
    'CantonS'    'F'     5     1 
```
<p style="text-align: left">
3. Generate a logical filter indicating which ROIs contained female flies:
<br/>
</p>

```matlab
% create logical filter for which traces belong to female flies
is_female = cat(1,expmt.meta.labels_table.Sex{:}) == 'F';
is_male = ~is_female;
```

<p style="text-align: left">
4. Calculate the mean speed for each individual and, using the filter created above, calculate the average speed for each sex:
<br/>
</p>

```matlab
% calculate average speed for each fly
avg_speeds = nanmean(speed);

% calculate average speed for all females and all males separate
avg_female_speed = mean(avg_speeds(is_female));
avg_male_speed = mean(avg_speeds(is_male));
```

## Next Steps

The topics covered in this tutorial are not an exhaustive list of the features and customization offered in MARGO. Learn more about getting the most out of MARGO:

