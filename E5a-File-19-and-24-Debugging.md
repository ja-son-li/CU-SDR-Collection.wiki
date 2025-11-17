Hi Prof Akos, 

Here's a list of things we've tried prior to our meeting this past week: Try navigation starting later in file (when tracking is better), subsets of PRNS, high elevation masks, high acquisition thresholds, higher PLL/DLL bandwidths, looked at ephemeris and excluded broadcast group delay == 0.

The following are the phenomenom we've observed and things we've tried so far since our last meeting:

**Comparison of Ephemeris Across Files 17-26**

Looking at the ephemeris across these files, files 17-26 show consistent and expected parameters for the ephemeris files for all PRNs. 

TOW from Ephemeris for PRN 10 (we've looked at all PRNs but are showing PRN 10)

421630
422350
423070
423790
424510
425230
425950
426670
427380
428100

File Number

17
18
19
20
21
22
23
24
25
26

To diagnose, we set the initial position in the least squares to be the truth location. After the first iteration, we'd expect the residuals to be clustered at the clock bias value +/- some small deviation. Instead we get these residuals (in m), where each one is varying at least 20 km off the mean. For reference, a cat 4 file only deviates by about 25 meters.

-2925161.96722798
-2741498.83577418
-3159555.84545451
-2925134.42972733
-2579896.26072358
-2961744.08220471
-3058466.74933732
-2843238.61130529
-2925150.97529164
-3337847.67938196

From these issues, it shows that up to the point at which the SDR finishes decoding the ephemeris, things are behaving normally. We then deduce that this must either be a clock sync issue or a pseudorange calculation issue. However, this can't be a clock sync issue because the sat times are correct and consistent from the ephemeris values. We confirm that this makes sense when we replace the initial position solution with the truth position and see large pseudoranges when we expect small values. Then, we looked at the pseudorange calculations. The pseudoranges are calculated via 3 things: the code phase, the TOW and the subframe start. Since the ephemeris are being decoded correctly, then the TOW and the subframe start must be correct which leaves any error in the pseudorange calculations from the code phase calculations. We confirm that this makes sense when we replace the initial position solution with the truth position and see large pseudoranges when we expect small values. We investigate the psedorange calculations by comparing with L5:

We see that the local time for E5a is: 4.230700812876658e+05

transmit time for E5 file 19 for each satellite are at the first epoch: 

423070.0124856657
423070.0110578095
423070.0073750208
423070.0044892275
423070.0053836175
423070.0112240323
423070.0000000813
423070.0013467103
423070.0033224371
423070.0057872064

We compared this to L5 which has a local time of: 4.230720836796206e+05

and transmit times of each PRN in file 19 for L5: 

423072.014877621
423072.010089974
423072.007187262
423072.005985528
423072.010445069
423072.002265633
423072.00690751
423072.000000093  

The consistency of these values for both E5a and L5 suggest that these aren't the issues.

Another bizarre phenomenom that  we've observed that may be related to the pseudorange error is that we see offset time values between E5a and L5 of either ~2 sec or ~10 msec. These values alternate between different files and we've observed that both offsets appear randomly in cat 4 files but are consistent across all PRNs in 1 file. It's worth mentioning that we observe the 2 sec offset in file 19.
