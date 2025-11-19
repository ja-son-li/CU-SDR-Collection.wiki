Here's a list of things we've tried prior to our meeting this past week: Try navigation starting later in file (when tracking is better), subsets of PRNS, high elevation masks, high acquisition thresholds, higher PLL/DLL bandwidths, looked at ephemeris and excluded broadcast group delay == 0.

To diagnose, we set the initial position in the least squares to be the truth location. After the first iteration, we'd expect the residuals to be clustered at the clock bias value +/- some small deviation. Instead we get these residuals below (in m), where each one is varying more than 20 km off the mean.

* -2925161.96722798
* -2741498.83577418
* -3159555.84545451
* -2925134.42972733
* -2579896.26072358
* -2961744.08220471
* -3058466.74933732
* -2843238.61130529
* -2925150.97529164
* -3337847.67938196

**Comparison of Ephemeris Across Files 17-26**

Looking at the ephemeris across these files, files 17-26 show consistent and expected parameters for the ephemeris files for all PRNs. 

TOW from Ephemeris for PRN 10 (we've looked at all PRNs but are showing PRN 10)

* 421630 (File 17)
* 422350 (File 18)
* **423070 (File 19)**
* 423790 (File 20)
* 424510 (File 21)
* 425230 (File 22)
* 425950 (File 23)
* 426670 (File 24)
* 427380 (File 25)
* **428100 (File 26)**

2 interesting things worth noting from this information are:
* file 19 of L5 shows a TOW of 423072, showing a 2 sec offset
* The step between each file for L5 is exactly 720 sec

A TOW offset could be introduce an issue with the pseudorange calculations which are dependent on the code phase, the TOW, and the subframe start index. We investigate the pseudorange calculations (which uses TOW to calculate the local time and transit time) by comparing with L5:

We see that the local time for E5a is: 423070.0812876658

transmit time for E5 file 19 for each satellite are at the first epoch: 

* 423070.0124856657
* 423070.0110578095
* 423070.0073750208
* 423070.0044892275
* 423070.0053836175
* 423070.0112240323
* 423070.0000000813
* 423070.0013467103
* 423070.0033224371
* 423070.0057872064

L5 has a local time of: 423072.0836796206

and transmit times of each PRN in file 19 for L5: 

* 423072.014877621
* 423072.010089974
* 423072.007187262
* 423072.005985528
* 423072.010445069
* 423072.002265633
* 423072.00690751
* 423072.000000093  

We see that the 2 sec offset exists in both the transit and local times between E5a and L5. When we investigate other files, we see this offset time value varies between E5a and L5 by either ~2 sec or ~10 msec. These values alternate between different files and we've observed that both offsets appear randomly in cat 4 files but are consistent across all PRNs in 1 file. It's worth noting that the INAV message for E5a is 2 sec so Prof Akos thinks that the SDR is latching onto the previous or next INAV message. However, I added and subtracted 2 sec to the ephemeris TOW and that didn't fix the issue. This further supports the theory that the TOW offset is not causing the pseudorange errors especially since we see other files with the 2 sec offset which are cat 4. This must mean the error lies in either the the code phase or subframe start index.




