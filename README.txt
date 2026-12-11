Experimental data
-----------------

Regime               Workbook          Frequency
Hopf-link            HFexpt.xlsx       19 kHz
Type-II semimetal    typeIIexpt.xls     16 kHz

Use ranges B2:Y26 for amplitudes and B30:Y54 for phases in both workbooks.
Replace absolute workbook paths with local filenames in fig2.m and fig3.m,
and with paths to the parent folder in supplementary/S7.m.

Voltages were measured with a lock-in amplifier. Readings were set to zero
if they fluctuated below 0.3 mV or stopped changing across successive sites
farther from the driven node. Stable readings were otherwise retained.
Row 26 gives the current for each driven node, calculated as
I = (V_source - V_driven) / R_series.

Main figures
------------

1. fig1/ | Run fig1.m with t = 1 and delta = 0.39. The variable gama is t1.

   gama        Spectrum and inset    GBZs       Non-Bloch bands
   1           Fig. 1(c)             Fig. 1(f)  Fig. 1(i)
   t + delta   Fig. 1(d)             Fig. 1(g)  Fig. 1(j)
   2.25        Fig. 1(e)             Fig. 1(h)  Fig. 1(k)

   The archived default is gama = 0.61. At gama = t + delta, add
   abs(A2) < 1e-12 to the singular-limit branch and omit the blue GBZ
   contour. For gama = 2.25, widen the real-energy axis.

2. fig2/ | Run fig2.m for the reconstructed GBZs and spectra. Hopf-link
   settings give Fig. 2(d,f). For Fig. 2(e,g), select the type-II workbook,
   omega, C1, and E1/E2 blocks. Use C1 = 120 nF or 270 nF, respectively,
   with C2 = 120 nF and C3 = 47 nF in both cases.

3. fig3/ | Run fig3.m for the open-chain eigenstate profiles in Fig. 3(a,b).
   For Fig. 3(c,d), select the type-II workbook and frequency, set t1 = 2.25,
   and switch the band-index blocks in the main script and VRpaixu.

4. fig4/ | Run fig4.m for the A- and B-sublattice voltage responses to
   excitation at B6 in Fig. 4(a,b). For Fig. 4(c,d), select the embedded
   type-II amplitude and phase arrays, set phaseBranch = 'typeii' and
   fTheory = 16000, and use tRTheory = 2.64 and tLTheory = 1.86.

Supplementary figures
---------------------

Run these scripts from supplementary/.

Figs. S1–S2  S1S2.m      Spectra, GBZs, bands, and eigenstate profiles.
                         The archived default is gama = 0.61.
Fig. S3      blochS3.m   Bloch bands on the unit circle (default t1 = 2.25).
Fig. S4      phaseS4.m   Theoretical phase diagram.
Fig. S6      S6.m        Voltage decay fits. Run with phaseName = 'hopf' and 'typeii' in turn.
Fig. S7      S7.m       plots the phase difference between the A and B sublattice components of eigenmodes reconstructed from experimental circuit measurements and tabulates the results in MATLAB.
