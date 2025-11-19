**Galileo Constellation ICD**

https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo_OS_SIS_ICD_v2.1.pdf
The bible for the E5 signal

**Double Sideband Receiver using Single Sideband correlation**

https://insidegnss.com/getting-to-e5-with-ease-an-altboc-double-sideband-receiver-based-on-single-sideband-correlation/
Explains how to do a combined receiver using E5a and E5b correlation

**Galileo E5 ICD Supplement**

https://www.researchgate.net/publication/242169981_The_Galileo_E5_AltBOC_Understanding_the_Signal_Structure
Adds some more explanation as to why the E5 signal is designed and operated 

**ESA navipedia: Galileo Signal Plan**

https://gssc.esa.int/navipedia/index.php/Galileo_Signal_Plan
some helpful figures and basic info

**Iono Dispersion**

https://web.stanford.edu/group/scpnt/gpslab/pubs/papers/Gao_IONAM_2007.pdf
iono dispersion across the wideband will cause correlation loss. e.g. at 8 TECU, e5a will be half wavelength advanced of e5b. 

**Compensation Techniques:**

https://link.springer.com/article/10.1007/s10291-014-0397-1#Sec3
To compensate for the wideband dispersion, we can use an [all-pass filter](https://en.wikipedia.org/wiki/All-pass_filter)


Testing on File 1

From E5b tracking of this file 
<img width="551" height="287" alt="image" src="https://github.com/user-attachments/assets/299215d2-8b27-418b-8a01-8f37bf178e02" />


acq just e5b

<img width="522" height="447" alt="image" src="https://github.com/user-attachments/assets/9709d5b6-73cf-433f-811e-73e516f334c2" />

acq e5 combined

<img width="522" height="447" alt="image" src="https://github.com/user-attachments/assets/539adc76-705a-44f4-9593-8aaefabc97cb" />

Acq e5 combined (no secondary code)

<img width="510" height="439" alt="image" src="https://github.com/user-attachments/assets/0b0a795e-38bf-4236-8a58-de3be1f9d5cf" />


**Secondary Codes**

<img width="665" height="438" alt="image" src="https://github.com/user-attachments/assets/aeb09ed6-5829-4f3c-bedc-c4ea6ffecaa0" />

CS41 hex E
CS201 842E9


**spectrum** 

<img width="550" height="446" alt="image" src="https://github.com/user-attachments/assets/dc67fd4a-fab0-4746-8536-b768e64f4106" />


<img width="550" height="446" alt="image" src="https://github.com/user-attachments/assets/780f6c10-c26f-4dbf-ab9c-caec7d3a647b" />

**Autocorrelation**

<img width="550" height="446" alt="image" src="https://github.com/user-attachments/assets/a7440249-7954-4985-a3ba-258758359def" />


Effective 'edge rate' is double subcarrier or 30.69 MHz since in a BOC modulation, the carrier causes a bit flip twice a cycle.  