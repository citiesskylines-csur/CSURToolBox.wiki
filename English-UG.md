## 1. Overview

CSUR Toolbox contains a series of important tools for CSUR 2.0.

Main features:

1. Provide a UI panel which makes it easy to find CSUR roads
2. Make it much easier to select roads with offsets on the map by clicking on road models instead of clicking on their center lines.
3. Pillars will be adjusted to the offsets when you are building elevated CSUR roads with offsets.
4. Smooth lane shifts

Bug fixes:

1. Fixed lack of available lanes in some CSUR 8DR (and more lanes) roads as outside connections.
2. Fixed cims stopping on the intersections when directly connecting double-direction roads with different numbers of lanes. (e.g. 6DR & 8DR)
3. Fixed lack of lane connectors when using TM:PE.

## 2. How to enable CSUR ToolBox

- Find "CSURToolBox" mod in Content Manager, enable it.
- Then, you can find a toggle button on the right ![UI Toggle Button](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/Button.png) in gameplay.
- Click on the button to show / hide the UI panel and you can drag & drop it onto your favourite place.

## 3. Introductions to CSUR UI Panel

The UI panel is divided into 7 sections below:

![UI Panel](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/overview.jpg) 

|#|Section Name|Features|
|:---:|:---:|:---:|
|1|Title|Drag & drop UI position|
|2|Preview panel|Show icon of selected road|
|3|Styles panel|Switch styles of roads with same types|
|4|Target lane offsets|Select lane offsets at the end of the road|
|5|Origin lane offsets| Select lane offsets at the beginning of the road |
|6|Adjustments|Adjust selections of section 4 & 5|
|7|Close button|Hide UI Panel|

### 3.1 Title

Left click, hold & drag it to move the panel.

### 3.2 Preview panel

Shows the road icon when the selection has a match, or "Not found" will be shown.

### 3.3 Styles panel

|Button|Name|Features|
|:---:|:---:|:---:|
|![one-way](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/single.png)|One-way|Make a one-way road as the selections in the lane offset panels|
|![two-way](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/dual.png)|Two-way|Make a two-way road (with **mirrored** layout on the opposite direction)|
|![asymmetric 1](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/asym1.png)|Asymmetric +1 lane|Add **one** more lane in the forward direction based on **two-way roads**|
|![asymmetric 2](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/asym2.png)|Asymmetric +2 lanes|Add **two** more lanes in the forward direction based on **two-way roads**|
|![u-turn](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/uturn.png)|U-turn lane|Add a **U-turn** lane in the forward direction based on **two-way roads**|
|![sidewalk & bike lanes](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/bike.png)|Sidewalk & bike lanes|with both sidewalk and bike lanes|
|![sidewalk only](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/human.png)|Sidewalk only|with sidewalk only|
|![plain road only](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/nohuman.png)|Plain road only|without sidewalk and bike lanes|

### 3.4 Target lane offsets panel

Select lane offsets at the end of the road segments.

### 3.5 Origin lane offsets panel

Select lane offsets at the beginning of the road segments.

> Each button on these two panels represents the offsets of each lane.
>
> ![offsets](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example4.png) 
>
> **NOTE**: All the selected lanes are **one-way**. All the two-way roads are derived from one-way roads on the panel.

The offset starts from `L2` on the left. The black `C` (no offsets) divides the panel into the left green `L` offsets and the right blue `R `offsets.

For example, we want to select the common-used 6DR (6 lanes, two-way), we can select `1`, `2`, `3` on both panels.

![to select 6DR](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example3.png) 

The buttons with a `P` on the second row are the numbered offsets with an additional offset of half-lane. 

![offsets with an additional P](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example5.png) 

The models of two adjacent offsets (single lane) will have overlaps since the fence are not zero-width. In this case, you can select one numbered and another with an additional `P` to avoid the overlaps.

For example:

![4R = 2R 2R4P & 4R 1R5P = 3R 2R5P](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example6.png) 

To connect a `4R` with a `2R` & `2R4P`.

From: `4R`, selects `1`, `2`, `3`, `4`;

To: `2R`, selects `1`, `2`; `2R4P`, selects `3P`, `4P`.

![4R = 2R 2R4](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example1.png) 

To connect a `4R` & `1R5P` with a `3R` & `2R5P`杩炴帴鏃?
From: `4R`, selects `1`, `2`, `3`, `4`; `1R5P`, selects`5P`;

To: `3R`, selects `1`, `2`, `3`; `2R5P`, selects `4P`, `5P`.

![4R 1R5P = 3R 2R5P](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example2.png) 

## 3.6 Adjustments panel

These three buttons are used for adjusting the selections on the lane offset panels.

|Button|Name|Features|
|:---:|:---:|:---:|
|![duplicate](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/copy.png)|Duplicate|Duplicate selections from ** From** panel at the **bottom** to **To** panel at the **top**.|
|![swap](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/swap.png)|Swap|Swap selections between from & to panels (reverse construction).|
|![reset](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/clear.png)|Reset|Reset both panels and clear all the selections.|

## 3.7 Close button

You can hide CSUR UI by clicking on the close button, or you can click on the CSUR toggle button.
