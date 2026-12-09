# Mobila system (DA268A)

Lab work from this course at Malmö University. The course covered how mobile and wireless systems work, from radio signals, modulation and bandwidth to short-range wireless technologies such as Bluetooth, Bluetooth Low Energy and WiFi, and the environmental and social side of mobile technology.

This repository has no code. Lab 1 was measurements with lab instruments, Lab 2 was a written case analysis with a prototype configured through AT commands, and the sustainability assignment was a written report. The lab reports themselves are not included.

| Assignment | What it was about |
|---|---|
| Lab 1 | Signals in the frequency domain, AM and FM modulation and bandwidth, measured with an oscilloscope and function generators |
| Lab 2 | Car-sharing drop-off validation with Bluetooth Low Energy beacons, prototyped on u-blox ODIN-W2 modules with AT commands |
| Sustainability | A report on energy use and optimisation in mobile systems |

## Lab 1: Modulation and the frequency domain

The lab was done in pairs with a function generator and an R&S HMO1002 digital oscilloscope. The first part used the oscilloscope's FFT function as a simple spectrum analyser to look at the frequency content of signals, with settings such as the number of points, the window function and the span and centre frequency. It also practised converting between dBV and volts and between peak and RMS values. The second part built an AM signal from two function generators and measured its modulation index from the waveform and its carrier and sidebands in the spectrum, which gives the bandwidth. The third part did the same kind of measurements on an FM signal. The answers, calculations and photos of the oscilloscope screen were filled in directly in the lab document.

## Lab 2: Car-sharing drop-off validation

The case was a car-sharing company that wants to check that a rented car is returned inside one of its approved parking zones. Each zone has a Bluetooth beacon with a unique identifier, and when the car is within range of a beacon it knows which zone it is in, after which it gets WiFi login details so it can tell the company's system to end the rental.

The report compares Bluetooth, Bluetooth Low Energy and WiFi for this case in terms of power use, range, precision and cost, and argues that BLE suits zone identification because it uses little power and supports beacons without pairing. It also discusses the conditions for range, mobility, power supply and internet access, and the role a u-blox ODIN-W2 module could play as a beacon in a parking zone. The prototype was set up on ODIN-W2 modules with AT commands, which put the module in BLE peripheral mode, give it a recognisable name, configure it for the Serial Port Service so data can be sent over BLE, save the settings and switch it to data mode. The report ends with observations on what the case left unclear, such as how the beacons are powered and how large the zones are, and a recommendation for how to take it further.

## Sustainability: Energy use in mobile systems

A written report on the energy use and environmental impact of mobile systems. It covers the impact of hardware production, network efficiency and 5G, materials and batteries, the rebound effect where efficiency gains lead to more use, the growth of data traffic and generative AI, and the social side through digital inclusion and the UN sustainable development goals.
