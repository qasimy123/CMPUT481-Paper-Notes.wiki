_Link to [Paper](https://eclass.srv.ualberta.ca/pluginfile.php/8768295/mod_resource/content/3/psrs.pdf)_

### Notes

* Intro

* Algorithm
The algorithm consists of 4 phases that divide the work, load balance, and generate the final sorted list

1. Phase 1
* Each processor get contiguous n/p items.
* Each processor sorts using a sequential sort (quicksort used in the paper)
* Take samples of the locally sorted blocks
2. Phase 2
