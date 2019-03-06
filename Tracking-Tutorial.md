### Contents
1. [Tutorial Overview](#tutorial-overview)
2. [Setting Video Input](#setting-video-input)
3. [Detect ROIs](#detect-rois)
4. [Manually Edit ROIs (optional)](#manually-edit-rois-optional)
4. [Initialize Reference](#initialize-reference)
5. [Sample Tracking](#sample-tracking)
6. [Setting mm unit conversion (optional)](#set-mm-unit-conversion-optional)
7. [Set Experiment Options](#set-experiment-options)
8. [Start Tracking](#start-tracking)

## Tutorial Overview

This tutorial will use the following sample video to demonstrate basic setup, parameter tweaking, and some of MARGO's utilities for a simple tracking experiment:

 ```
 ../margo/sample_videos/singletrack_48arena_high_contrast.mp4
 ```

 ## Setting video input

<p>
 1. Switch the image input source to <i>video</i>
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

![gif test ><](#images/setup_tutorial/basic_tracking_sample.gif)

## Detect ROIs

<p>
1. Initiate ROI detection by clicking <i>Detect ROIs</i>
<br/>  
</p>

<p>
2. Click and drag a rectangle in the preview window to place a new ROI grid
<br/>
</p>

<p>
3. Edit the number of rows and columns to match the dimensions of the arenas (6 x 8)
<br/> 
</p>

<p>
4. If necessary, adjust the positions of the individual grid corners
<br/><br/>
</p>


<figure style="text-align: left">
    <img src="images/setup_tutorial/grid_roi_detection.gif">
    <br/>     <br/> </figure>

## Manually edit ROIs (optional)

Through the manual ROI editing option, we can add and remove ROIs. Inspection of the sample video shows that the flies in ROIs #28 and #35 never move over the duration of the video. To remove these ROIs from the tracking:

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

## Initialize Reference

<p style="text-align: left">
    1. Initialize background referencing by clicking <i>Initialize Reference</i>
</p>

<figure style="text-align: left;">
    <img src="images/setup_tutorial/click_initialize_ref.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. By default, the image preview will show the current background reference image. Switch the display mode to <i>threshold</i> to view the thresholded background subtraction image.
</p>

<figure style="text-align: left;">
    <img src="images/setup_tutorial/switch_display_thresh.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. Adjust the <i>Tracking Threshold</i> slider until a small amount background pixel noise remains. Low levels of background noise can easily be filtered out through by adjust the minimum blob size. Setting the tracking threshold as low as possible ensures that the tracked objects are as large as possible.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/adjust_tracking_threshold.gif">
    <br/>     <br/> </figure>

<p style="text-align: left">
4. Overlay trace IDs and use the <i>Display</i> menu to view to inspect the background reference image as it develops (optional).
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

<p style="text-align: left">
1. Initialize above threshold pixel distribution sampling by clicking <i>Sample Tracking</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_sample_tracking.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. By default, the thresholded background subtraction image is sampled across 100 frames. Once the sampling is complete, the <i>Experiment</i> control panel will be enabled.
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

<p style="text-align: left">
1. Set labels for the ROIs information by clicking <i>Enter Labels</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_enter_labels.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. Label the flies in the first half of the ROIs as <i>female</i> and the second half as <i>male</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/labels_utility.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
3. Set the save directory by clicking <i>Select Save Location</i>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/click_save_path.png">
    <br/>     <br/> </figure>

## Start tracking

<p style="text-align: left">
1. Click the play button to initiate tracking
<br/>
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/expmt_control_panel.png">
    <br/>     <br/> </figure>

<p style="text-align: left">
2. Wait for tracking to complete. Preview window display mode and tracking parameters can be adjusted in during tracking. Tracking can be terminated early by selecting the stop button, at which point the tracking data can be saved or deleted.
</p>

<figure style="text-align: left">
    <img src="images/setup_tutorial/start_tracking.gif">
    <br/>     <br/> </figure>