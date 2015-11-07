# EXTRACT

## Overview
- Movie preprocessing:
     - The movie is median filtered in space to remove the camera artifacts of the miniscope. This should not be necessary for two photon datasets.
     - Spatial linear filtering is applied (currently wiener filter) to remove noise in the frames.
     - Temporal linear filtering (gaussian or wiener) to further remove noise.
- Singular Value Decomposition is done on the movie extracting only top K of the singular components.
- Cell spatial weights are calculated using the source separation algorithm.
- The original df/f movie is loaded again and the traces are extracted using least squares.

# Opts
What you need to know about the input argument `opts`:
`opts` is an optional argument with struct that defines some useful parameters such as
- `opts.spat_medfilt_enabled` (Default: `1`) : Enable spatial median filtering. I wouldn't recommend doing this if you don't have non-biological artifacts (e.g. hot pixels, dead pixels).
- `opts.spat_medfilt_halfwidth` (default: `1`) : Median filtering is done in a square neighborhood `[n,n]` where `n = 1+2*opts.spat_medfilt_halfwidth`.
- `opts.spat_linfilt_enabled` (Default: `1`) : Enable spatial linear filtering. This is very useful because the algorithm depends on the movie summary calculated by SVD and not the whole movie, and noise removal is very helpful for SVD.
- `opts.spat_linfilt_halfwidth` (default: `1`) : Linear filtering is done in a square neighborhood `[n,n]` where `n = 1+2*opts.spat_linfilt_halfwidth`.
- `opts.temporal_smooth_enabled` (default: `1`) : Enable temporal smoothing. This is also useful for the same reasons explained in the `opts.spat_linfilt_enabled` bullet.
- `opts.temporal_smooth_filter` (default: `'gauss'`) : `'gauss'` option convolves the pixels traces with a gaussian kernel with standard deviation `2`. `wiener` option does wiener filtering, which is computationally more extensive.
- `opts.temporal_smooth_len` (default: `21`) : length of the filter kernel.
- `opts.subsample_time` (default : `'off'` ) : If you set it to `'uniform'`, it subsamples time uniformly. In this case `opts.subsample_time_ratio` has to be `1/n` where `n` is an integer. If you set it to `'random'`, then a nice randomized SVD algorithm is used subsample the frames, and you can set `opts.subsample_time_ratio` to anything you wish as long as it is less than `1`. 
- `opts.subsample_time_ratio` (default : `0.5`) : refer to above. 
- `opts.trim_pixels` (default: 0.4) : As long as the move is not extremely dense in cells, it is useful to get rid of some of its pixels both for the sake of reducing noise and speeding up the computation. The script eliminates the pixels that fall under `[opts.trim_pixels]`th quantile of the max-projection image. Some movies might have many cells, or may have residual bright landmarks. Use this parameter with caution in that case. 
- `opts.svd_num_comp` (default:1000) : This many singular components are extracted at the SVD step. Unfortunately there is no single best way to choose this parameter. On the other hand, I made some modifications in the algorithm to explore the the space of singular vectors and, for each candidate cell, choose the best possible number of components. One thing that is useful for me is for you to try different values here and send me your outputs so I can devise an OK method to automatically choose the number of components:)
- `opts.save_SVD` (default: `1`) : If 1, the script saves the SVD output, which is nice when you want to run the extraction algorithm maybe with different extraction parameters and don't want to go through preprocessing and SVD again. The output is saved as  `svd_[timestamp].mat`
- `opts.existing_SVD_file` (default : `''`) : make this a string with the path to a previously saved SVD file to skip preprocessing and SVD and run extraction with the provided SVD file.
- `opts.ss_num_comp` (default:  `opts.svd_num_comp`) : In the case that you want to run extraction with an existing SVD file using less SVD components, you can set it to what you like and the cell extraction will only regard the first `opts.ss_num_comp` components.
- `opts.ss_max_num_sources` (default: `1500`) : Upper bound on the number of cell candidates to extract. Although it is not a critical parameter, lower values will lead to less computational load.
`opts.cell_size_threshold` (default: `0`) : When too many SVD components are given, the algorithm might end up finding junk cells that are very small. This parameter is for preventing this from happening using our prior knowledge of a minimum expected size of a cell in the FOV. You can leave it at `0` initially and run the extraction with a previously calculated SVD output with a nonzero value if you see many such junk cells.


## Opts: non-essential

Some parameters that are not very essential:

-`opts.num_partition_x` (also `opts.num_partition_y`, defaults: `1` for both) : you can set this larger than `1` for very large pixel sizes. I wouldn't recommend doing this for miniscope movies (ones which are at least 2x downsampled).
-`opts.overlap_x`(also `opts.overlap_y`, defaults: `25` for both) : Size of pixel overlap between two adjacent partitions.
-`opts.disable_GPU`: (default: `0`) The extraction algorithm uses GPU for a large matrix multiplication whenever a a graphics card with required CUDA support exists on a machine. You can make the algorithm not use the graphics card by setting this to `1`.
-`opts.mem_occup_ratio_CPU` (default: `0.8`) : For some memory intensive tasks the available memory on the machine is checked and variable sizes are calculated accordingly. This parameter determines the proportion of the available computer memory to use for such tasks.
-`opts.mem_occup_ratio_GPU` (default: `0.7`) : Same as above for tasks done on GPU.
-`opts.remove_duplicate_cells` (default: `0`) : If set to `1`, the script checks the cell overlaps and eliminates cells that overlap with other (bigger) cells. This is useful if you want to partition the movie into overlapping portions and bring everything together in the end, but not recommended if it is not the case.