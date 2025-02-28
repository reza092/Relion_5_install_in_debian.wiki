## CTF estimation
* I/O:
>micrograph.star

>No

>No

>Astigmastist(A)- 100

* CTFFIND-4.1
>executable location

>No

>Yes (negative stain, astigmatism and phase shift difficult to fit with high contrast data)
> running with the 'No' here gives poor CTF estimate

* Running: 
>MPI- 4

>No

## Topaz trained particle picking
* I/O: 

>../micrograph.star (from import job)

>2.4

>No

>No

>Yes

* Topaz:
>relion_python_topaz

>400

>No

>Topaz picking - Yes

>Trained topaz model: ../topaz model_epoch10.sav

>No
* autopicking:
>0.05

>400

>1.1

>-999

>Yes

>No

>0

>No (using cpu)

* Running:
>4 MPI procs

>No

[run time 17.4min]
![image](https://github.com/user-attachments/assets/bfa3d0e3-053b-4a17-a15e-d0550c07afb8)

## Particle extraction
* I/O:
imported micrograph (no CTF correction)
topaz picked particle coordinates-autopick.star
No
float16? Yes
* extract
256
No (negative stain particles are already inverted, white color)
Yes
(pix)- -1
stddev white - -1
stddev black - -1
Rescale? Yes (can be No as the pixel is kept same as particle box size=256)
256
FOM threshold? No
* Running:
MPI - 4
![image](https://github.com/user-attachments/assets/c60d7f3f-e9da-4499-8b21-78a76a4cc97f)



