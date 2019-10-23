Split the Bible videos in sign language into verses. In any language. Sorted in subfolders. Intelligently. Automatically.

It will only split the missing verses. Or of which there is an updated version.

## How to use

`python jw-signs <input> [options] <output folder>`

In some versions of macOS you must replace `python` with` python3`


### `input`

Required. Directory of a specific video file, or the folder where the videos are. Type the path in quotes `""`


### `options`

* `--book` Select a booknum of the Bible

* `--hwaccel` Advanced. Split videos with hardware acceleration (NVIDIA cards only). You must install the latest [driver of your card](https://www.nvidia.com/Download/index.aspx?lang=en) and the software [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit). Look at [this page](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix) to see if your NVIDIA card is compatible. You must verify in both tables (NVENC and NVDEC) that your card is compatible with ** H.264 **. `--hwaccel` has been successfully verified with the GeForce GTX 1050 card.


### Output folder

Required. At the end of everything you must indicate the folder where the videos will be cut. Type the path in quotes `""`

If you are on Windows, you will find the path in the address bar of the open folder. If you are in macOS, select the folder and press `Cmd ⌘` + `Alt ⌥` + `C` to copy the path.


## Examples

* Search for videos in the `Bible downloads` folder and split them in the `Bible` folder

    `python jw-signs "C:\Bible downloads" "C:\Bible"`

* Search for Genesis videos in the `Bible downloads` folder and split them with hardware acceleration in the `Bible` folder

    `python jw-signs "C:\Bible downloads" --book 1 --hwaccel "C:\Bible"`

* Split the video `nwt_19_Ps_SCH_10_r720P.mp4` in the `Bible` folder

    `python jw-signs "C:\Bible downloadsnwt_19_Ps_SCH_10_r720P.mp4" "C:\Bible"`