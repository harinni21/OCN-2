# Voltage---Current-Characteristics-of-LED/LASER
---
## PROCEDURE for LED CHARACTERISTICS
- Make sure that the FOM-1A module is OFF.
- Keep the intensity control plot fully anticlockwise.
- Keep signal selector switch on CW position.
- Turn ON the FOM-1A module. The current display should show 00.0 and the voltage display should show the garbage value.
- Turn the intensity control pot slightly in the clockwise direction, until the current display shows 00.1 mA.
- Record the current in mA and the corresponding voltage in volts.
- Repeat the procedure for current readings in steps of 00.1 mA upto the 45mA. Record the current in mA and the corresponding voltage in volts.
- Plot the graph for current (mA) vs Voltage (V).
- Find out the Threshold Current \(I_th\) in mA from the I-V graph.
## PROCEDURE for LASER CHARACTERISTICS
- Make sure that the FOM-1B module is OFF.
- Keep the intensity control plot fully anticlockwise.
- Keep signal selector switch on CW position.
- Turn ON the FOM-1B module. The current display should show 00.0 and the voltage display should show the garbage value.
- Turn the intensity control pot slightly in the clockwise direction, until the current display shows 00.1 mA.
- Record the current in mA and the corresponding voltage in volts.
- Repeat the procedure for current readings in steps of 00.1 mA upto the 45mA. Record the current in mA and the corresponding voltage in volts.
- Plot the graph for current (mA) vs Voltage (V).
- Find out the Threshold Current \(I_th\) in mA from the I-V graph.

---
## THEORY
In an optical fiber communication system, the electrical signal is first converted into an optical signal using an **E/O conversion device** such as an LED. The optical signal is transmitted through the fiber and then retrieved in its original electrical form using an **O/E conversion device** such as a photo detector.

Key points:
- **LEDs**:  
  - Emitters vary due to chip fabrication technologies.  
  - Important parameters: peak wavelength, conversion efficiency, optical rise/fall times, max forward current, forward voltage.  
  - Linear optical output with respect to forward current in a certain region.  

- **Photodetectors**:  
  - Types: photoconductive, photovoltaic, transistor-type, diode-type.  
  - Important parameters: response time, wavelength sensitivity, responsivity.  

- **Numerical Aperture (NA)**:  
  - Defines the acceptance cone of the fiber.  
  - Light must enter within this cone to be transmitted properly; otherwise, it refracts out of the core.  

---
## Circuit diagram


<img width="1200" height="1600" alt="LED" src="https://github.com/user-attachments/assets/63eb3148-1b18-48c6-9fc4-655e38172f32" />

---

## TABULATION LED Characteristics (850 nm)

<img width="1600" height="1537" alt="image" src="https://github.com/user-attachments/assets/51c6c5d9-f192-4ae1-9ef7-e515aad3e7a6" />


<img width="1200" height="1600" alt="Laser" src="https://github.com/user-attachments/assets/2c3bfdae-b491-4496-8090-f404c79241db" />

## TABULATION LASER Characteristics (1310 nm)

<img width="1600" height="1236" alt="image" src="https://github.com/user-attachments/assets/45cbccae-d6c4-4647-ae75-11d7cea7cdd9" />

---

## MODEL GRAPH

<img width="1344" height="1080" alt="image" src="https://github.com/user-attachments/assets/34954bbe-0c36-4312-9393-6e2d862acc6d" />

---

## RESULT
- The VI characteristics of the fiber optic LED and LASER were studied.  

