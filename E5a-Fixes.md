

Testcase 19:

Saw residuals were really bad with a funky navigation solution which suggested a timing issue. 
<img width="1985" height="1041" alt="image" src="https://github.com/user-attachments/assets/a25d04ac-a594-4f3b-be1d-628265a4af2a" />

To diagnose, I set the initial position in the least squares to be the truth location. After the first iteration, I'd expect the residuals to be clustered at the clock bias value +/- some small deviation. Instead I get these residuals... 

