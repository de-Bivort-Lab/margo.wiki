# Introduction

### Contents
1. [Installation](#installation)
   - [Prerequisites](#prerequisites)
   - [MARGO installation](#margo-installation)
2. [Quickstart Guide](#quickstart-guide)
3. [Overview](#overview)
   - [Tracking modes](#tracking-modes)
   - [Data Output](#data-outputs)
   - [Hardware](#hardware)
4. [Experimental workflow](#experimental-workflow)
   - [Video Input](#select-video-input)
   - [Define ROIs](#define-rois)
   - [Initialize Background](#initialize-background-reference-image)
5. [Optimizing MARGO](#optimizing-margo)

## Tutorial Overview

This tutorial will use the following sample video to demonstrate basic setup, parameter tweaking, and some of MARGO's utilities for a simple tracking experiment:

 ```
 ../margo/sample_videos/singletrack_48arena_high_contrast.mp4
 ```

 ## Setting video input

 1. Switch the image input source to *video*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/video_input.png">
</figure>

 2. Click *select files* and browse to the sample video provided

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/video_panel.png">
</figure>

3. Preview the video file by clicking *Start Preview*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/basic_tracking_sample.gif">
</figure>

## Detect ROIs

1. Initiate ROI detection by clicking *Detect ROIs*

2. Click and drag a rectangle in the preview window to place a new ROI grid

3. Edit the number of rows and columns to match the dimensions of the arenas (6 x 8)

4. If necessary, adjust the positions of the individual grid corners

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/grid_roi_detection.gif">
</figure>

## Manually edit ROIs (optional)

Through the manual ROI editing option, we can add and remove ROIs. Inspection of the sample video shows that the flies in ROIs #28 and #35 never move over the duration of the video. To remove these ROIs from the tracking:

1. Open the menual ROI editing utility by selecting *Options* > *edit ROIs*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/select_edit_rois.png">
</figure>

2. Right click on the target ROIs to remove them. Press the *Enter* key when finished to close ROI editing.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/roi_editing.gif">
</figure>

## Initialize Reference

<p style="text-align: left; padding: 60px 0px 35px">
    1. Initialize background referencing by clicking <i>Initialize Reference</i>
</p>

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/click_initialize_ref.png">
</figure>

2. By default, the image preview will show the current background reference image. Switch the display mode to *threshold* to view the thresholded background subtraction image.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/switch_display_thresh.png">
</figure>

3. Adjust the *Tracking Threshold* slider until a small amount background pixel noise remains. Low levels of background noise can easily be filtered out through by adjust the minimum blob size. Setting the tracking threshold as low as possible ensures that the tracked objects are as large as possible.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/adjust_tracking_threshold.gif">
</figure>

4. Overlay trace IDs and use the *Display* menu to view to inspect the background reference image as it develops (optional).

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/centroid_numbers.gif">
</figure>

5. Accept the background reference image by clicking *Accept* next to the tracking threshold slider

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/accept_tracking_threshold.png">
</figure>

## Sample Tracking

1. Initialize above threshold pixel distribution sampling by clicking *Sample Tracking*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/click_sample_tracking.png">
</figure>

2. By default, the thresholded background subtraction image is sampled across 100 frames. Once the sampling is complete, the *Experiment* control panel will be enabled.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/sample_tracking.gif">
</figure>

## Set mm unit conversion (optional)

By default MARGO will measure distances in pixels. By measuring the pixel length of an object with a known length in mm, we can create a mm per pixel unit conversion factor.

1. Open the *distance scale* utility under the *Options* menu

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/select_distance_options.png">
</figure>

2. In the distance scale dialog, set the *target size* parameter to the diameter of one of the arenas (28mm) and click *Draw new line* to initialize the measurement.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/draw_new_line.png">
</figure>

3. Click and drag in the preview window along the diameter of an arena to place a new line. Adjust the line end points if necessary.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/roi_measurement.png">
</figure>

4. Close the *distance scale* utility to accept the measurement. Setting the unit conversion will automatically convert distance parameters from pixels to mm and area parameters from pixels<sup>2</sup> to mm<sup>2</sup> (e.g. blob min/max area should change from 5/150 pixels<sup>2</sup> to ~0.65/12mm<sup>2</sup>).

## Set experiment options

1. Set labels for the ROIs information by clicking *Enter Labels*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/click_enter_labels.png">
</figure>

2. Label the flies in the first half of the ROIs as *female* and the second half as *male*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/labels_utility.png">
</figure>

3. Set the save directory by clicking *Select Save Location*

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/click_save_path.png">
</figure>

## Start tracking

1. Click the play button to initiate tracking

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/expmt_control_panel.png">
</figure>

2. Wait for tracking to complete. Preview window display mode and tracking parameters can be adjusted in during tracking. Tracking can be terminated early by selecting the stop button, at which point the tracking data can be saved or deleted.

<figure style="text-align: left; margin: 20px 40px 35px">
    <img src="images/setup_tutorial/start_tracking.gif">
</figure>