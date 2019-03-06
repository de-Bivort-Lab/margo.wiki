## Contents

1. [Tracking Box](#confirm-camera-and-camera-mode)
2. [Individual Behavioral Arenas](#roi-detection)
   - [Arenas for automatic ROI definition](#arenas-for-auto-roi-definition)
   - [Arenas for grid ROI definition](#arenas-for-grid-roi-definition)
3. [Illumination](#illumination)
4. [Camera Configuration](#noise-profiling)
   - [Camera detection](#camera-detection)
   - [Camera modes](#camera-modes)
   - [Camera settings](#camera-settings)
5. [Experiment Settings](#experiment-settings)
   - [Select experiment](#select-experiment)
   - [Parameters](#parameters)
   - [Labels](#labels)
   - [Save Path](#save-path)
6. [Save Settings](#save-settings)


<br/>

## Tracking Box

Many of the challenges in achieving robust tracking over long time
scales that would be very difficult to solve by adjusting parameters in
the tracking can be entirely avoided by constructing a dedicated space
for tracking. Although a tracking box is not strictly
required, a box of the general configuration in the sample schematic
below may serve as a reference for good tracking conditions before
attempting to optimize other hardware or software parameters.
We recommend tracking setups with the following features:

1. opaque walls to block external light
2. overhead camera mount
3. bright, diffuse illumination source

<figure style="text-align: center; margin-top: 50px; margin-bottom: 50px">
    <img align="center" src="images/svg_converts/behavioral_box_isometric_painted_labels.svg" style=" width: 50%">
    <figcaption style="text-align: left; margin: 15px 30px 20px 30px">
        Sample tracking platform constructed from aluminum
        rails and acrylic plastic. Backlit behavioral arenas and opaque walls
        enhance ROI contrast and reduce imaging
        noise.
    </figcaption>
</figure>

In addition to walls, use clear sanded plastic, diffuser film, or paper
either between the illumination source and behavioral arenas or on the
floor of the arenas themselves to diffuse the light source. Having a
sanded or matte finish on all surfaces inside of the tracking box can
also help reduce reflections and glares inside the box.

<br/>

## Individual Behavioral Arenas

The choice of behavioral arenas depends on which of MARGO's two ROI detect modes are used: 

### Arenas for automatic ROI definition

Automatic detection mode works by finding bright regions of the image that are all roughly the same size. This means that ideal behavioral arenas used for automatic ROI
detection are backlit, transparent areas separated by opaque areas in
between.

<figure style="text-align: center; margin-top: 50px; margin-bottom: 50px">
    <img src="images/svg_converts/circular_arenas.svg" style=" width: 70%">
    <figcaption style="text-align: left; margin: 15px 30px 20px 30px">

    </figcaption>
</figure>
<p align="center">
   Sample arenas for automatic ROI detection. Arena floors are constructed of sanded clear acrylic, separated by 
   black acrylic.
</p>

<br/>

### Arenas for grid ROI definition

Grid detection mode works only on the assumption that ROIs will be
arranged in regularly spaced rows and columns. The user is prompted to
draw and adjust the position of one or more grids of any arbitrary
dimensions to specify ROIs. This means that behavioral arenas can be
anything with stereotyped dimensions. Wellplates of any dimensions make
ideal behavioral arenas for grid mode detection.

<figure style="text-align: center; margin-top: 50px; margin-bottom: 50px">
    <img align="center" src="images/svg_converts/housing_plate.svg" style=" width: 60%">
    <figcaption style="text-align: center; margin: 15px 30px 20px 30px">
        Sample arenas for grid detection.
    </figcaption>
</figure>

<br/>

## Illumination

Quality illumination is a prerequisite for high-quality tracking. An
ideal light source for tracking will have the following features:

1. As bright as possible without saturating camera
2. Uniformly bright across the imaging plane
3. Uniformly bright over time

We perform all of our tracking with infrared light. Using an infrared
light source and longpass filter on the camera has the dual benefit of
reducing sensitivity of the tracking to perturbation by most external
light sources and allowing for independent control of
visible light sources to deliver stimuli not visible to the camera. LCD backlight panels and [edge-lit two channel light panels](https://www.knema.com/edge-lit-led-panels.html) are examples of good illumination sources.

<br/>

## Camera Configuration

The appropriate configuration for your camera will largely depend on your particular experiment. Camera customization features are accessible under the "Hardware" menu bar. But before configuring the camera in MARGO, ensure that the camera and camera lens
are properly setup for tracking. The following are good guidelines for configuring your camera:

-   Exposure adjusted so that ROIs are near saturation

-   Lens focused on ROIs

-   Camera rigidly fixed to a camera mount

<br/>

### Camera detection

Camera support in MARGO is built on MATLAB's Image Acquisition Toolbox.
Before a camera can be detected by MARGO, the associated the associated
MATLAB camera adaptors must first be installed. The appropriate adaptor
to install will depend on the camera manufucturer. See MATLAB's tutorial
for complete instructions on [installing MATLAB camera support
packages](https://www.mathworks.com/help/imaq/installing-the-support-packages-for-image-acquisition-toolbox-adaptors.html).

Once the camera adaptors are installed, a list of available cameras and
camera modes should auto-populate upon launching MARGO. The list
available cameras can be refreshed under the hardware menubar.

<br/>

### Camera modes

MARGO will automatically detect available camera modes for operating at
different pixel resolutions and color bit depths. The tracking is
designed to work with 8-bit color depth because most tracking operations
are performed on binary images. It is also strongly recommended that
monochromatic cameras are used. By default, MARGO only tracks the green
color channel of RGB images.

<br/>

### Camera settings

Camera properties such as (e.g. exposure, shutter) can be adjusted under *Hardware* > *Camera* > *camera settings*. Because the configurable settings are specific to each device, the
properties that can be adjusted here will depend on your camera. Many
cameras have modes to automatically adjust the camera exposure time,
shutter speed, frame rate, gain or focus in real time. These modes are
also often enabled by default, which may be good for many applications
but is highly problematic for tracking. Constantly fluctuating images
will introduce a lot of noise into the tracking due to the sensitivity
of difference image to even minor changes from frame to frames.

To preview camera settings changes, click *Start preview* to initiate a preview display
and open the camera settings window. Keep in mind that the available settings and names of each property will be dependent on the camera. From the settings menu:

1.   Ensure that any automatic adjustment of camera settings (e.g. auto-exposure) is disabled

2.   Adjust exposure and shutter speeds until the preview is just below
    saturation

3.   Set max frame rate (target acquisition rate can be set lower in
    tracking parameters)

4.   Close window to save settings