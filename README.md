# Dispersion-Compensation
# Dispersion Compensation
KEERTHIVASAN A
212223060124
## Objective
Design and simulate a fiber optic system using dispersion-compensating fiber to reduce chromatic dispersion.

## Theory
<img width="1398" height="500" alt="image" src="https://github.com/user-attachments/assets/a922bb4a-e871-4643-96a5-b78350cfb8d1" />


Therefore, given target values for chromatic dispersion and attenuation loss plus specifications of the transmitter, fiber, and receiver, one can determine the lengths of the transmission fiber and the DCF by solving the above two equations simultaneously.

---

## Specifications
- **Output power:** 0 dBm  
- **Spectral width:** To be determined  
- **Operating wavelength:** 1550 nm  
- **Transmitter bit rate:** 2.5 Gb/s  
- **Transmission Fiber:** Corning SMF-28  
- **DCF:** See below  
- **Receiver sensitivity:** -35 dBm  
- **System margin + coupling loss attenuation:** 6 dB  

**DCF Parameters:**  
- Chromatic dispersion factor: –200 ps/nm-km at 1550 nm  
- Attenuation: 0.5 dB/km at 1550 nm  

---

## Calculations
1. Determine the maximum allowable fiber loss  
2. Determine the maximum allowable chromatic dispersion  
3. Based on the results of (1) and (2), determine the lengths of the transmission fiber and the DCF  

---

## Layout
The main physical components of this layout are:
1. **Transmitter:** Bit sequence generator, non-return to zero (NRZ) pulse generator, and a laser  
2. **Transmission fiber**  
3. **Dispersion compensation fiber (DCF)**  
4. **Receiver:** PIN detector and electrical filter  

**Notes:**  
- The NRZ scheme is used here. The signal does not return to zero between successive 1 bits, resulting in a narrower spectral width than a return-to-zero scheme.  
- Visualizer components included:  
  - Three Optical Time Domain visualizers (at transmitter output, after transmission fiber, and at the end of DCF)  
  - One Optical Spectrum Analyzer (at transmitter output, used to estimate spectral width)  

---

## Procedure
- Adjust the laser power to obtain 0 dBm transmission output.  
- Use the optical spectrum analyzer to determine the spectral width of the signal.  
  - Expect uncertainty since the spectrum is not clean.  
  - Provide a screen capture showing markers used to determine spectral width.  
- Set appropriate fiber lengths based on pre-lab calculations.  
- Run the simulation with all parameters set according to specifications.  
- Generate screen captures for inclusion in the report.  
- Measure:  
  - Optical power at receiver input  
  - Maximum Q factor  
  - Minimum BER  
- Record:  
  - Eye diagram  
  - Optical waveforms at transmitter output, junction between fibers, and receiver input  

---

## Further Simulation and Analysis
- Set the DCF length to 0 and run the simulation again.  
- Record similar measurements for comparison.  
<img width="693" height="517" alt="image" src="https://github.com/user-attachments/assets/730d6c5a-ae8d-42fc-b6ad-b44cc88f1240" />
<img width="692" height="519" alt="image" src="https://github.com/user-attachments/assets/67e4b6d4-f0f8-484a-af83-ca80ef498231" />
<img width="692" height="518" alt="image" src="https://github.com/user-attachments/assets/cd7e6a4b-0d23-4e3e-95b5-e24aec88f091" />

<img width="607" height="847" alt="image" src="https://github.com/user-attachments/assets/9e8e7276-1552-4291-b829-f52e91cc80b0" />

---

## Conclusions
Thus, the dispersion compensation technique using Dispersion Compensating Fiber (DCF) was successfully designed and simulated using OptiPerformer. The DCF was used to compensate for the chromatic dispersion introduced by the standard single-mode transmission fiber at an operating wavelength of 1550 nm. The simulation results showed that pulse broadening was reduced after dispersion compensation, resulting in an improved optical signal waveform and eye diagram. The system performance was evaluated using the received optical power, Q-factor, and bit error rate (BER). By comparing the system with and without DCF, the effectiveness of dispersion compensation in reducing inter-symbol interference (ISI) and improving signal quality was studied. Hence, the simulation verified that properly selecting the transmission fiber and DCF lengths helps achieve a reliable fiber-optic communication system.
