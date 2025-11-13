

Testcase 19:

Saw residuals were really bad with a funky navigation solution which suggested a timing issue. 
<img width="1985" height="1041" alt="image" src="https://github.com/user-attachments/assets/a25d04ac-a594-4f3b-be1d-628265a4af2a" />

The tracking results look good and the navigation decoding is passing the CRC check.

To diagnose, I set the initial position in the least squares to be the truth location. After the first iteration, I'd expect the residuals to be clustered at the clock bias value +/- some small deviation. Instead I get these residuals (in m), where each one is varying at least 20 km off the mean. For reference, a clean file only deviates about 25 meters. 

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

This makes me think it's not a tracking problem with one of the sats, but a system wide timing issue. 

Try navigation starting later in file (when tracking is better).

Subsets of PRNS failed. 
High elevation masks. 
High acquisition thresholds.
Higher PLL/DLL bandwidths.
Looked at ephemeris and excluded broadcast group delay == 0.

Looking at the Navresults running L5 gives this start time 
4.230720834037552e5

The first local time from E5 is 4.230700911379769e5 which is about 2 seconds behind. 

Testcase 24

<img width="1638" height="879" alt="image" src="https://github.com/user-attachments/assets/3a7cc6ab-7b0a-4745-9ca2-8e49c7126e97" />

