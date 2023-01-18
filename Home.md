
## Microwave quantum illumination using a digital receiver [1]

![image](https://user-images.githubusercontent.com/58069246/213047428-2c8ffbf7-39b5-4386-992d-7df6f0c805ef.png)

Quantum illumination is a technique that uses the properties of quantum mechanics, specifically entangled photon pairs, to improve the detection of low-reflectivity objects in environments with high levels of noise. It is particularly useful at low signal powers, making it a potential solution for applications such as non-invasive medical scanning and low-power radar. The experiment being described in the statement is investigating the use of quantum illumination at microwave frequencies. They generate entangled fields, which are beams of photons that have been linked in a certain way, to illuminate a room-temperature object located at a distance of 1 meter in a free-space detection setup. They also use a specific type of receiver called a digital phase-conjugate receiver, which is based on linear quadrature measurements, to detect the object. The result shows that it outperforms traditional techniques.

## entangled photon pairs
Entangled photon pairs are two photons that have been generated in such a way that they are connected or correlated in some way, even though they are physically separate. This correlation is a fundamental property of quantum mechanics and is described by the concept of quantum entanglement. Entangled photons have been found to have some unique properties that are not found in classical physics. These properties are used in a variety of quantum technologies, including quantum teleportation, quantum cryptography, and quantum illumination, which is the technique being discussed in the statement. In this technique, entangled photon pairs are used to improve the detection of low-reflectivity objects in environments with high levels of noise by exploiting the correlation between the two entangled photons.

## low-reflectivity objects 
Low-reflectivity objects are objects that do not reflect a significant amount of light or other types of electromagnetic radiation. These objects are often referred to as "low-contrast" or "low-visibility" objects because they are difficult to detect or see. Examples of low-reflectivity objects include objects that are dark, have a low albedo (the fraction of the incident light that is reflected by an object), or are hidden in environments with high levels of background noise. Low-reflectivity objects can be difficult to detect using traditional imaging or sensing techniques because the signal-to-noise ratio is low. This is where Quantum illumination comes in, it is a technique that uses entangled photon pairs to improve the detection of such objects by exploiting the correlation between the two entangled photons.

## quantum illumination at microwave frequencies
Quantum illumination at microwave frequencies is the application of the quantum illumination technique using microwave photons as the carriers of information. The microwave frequency range is typically defined as the frequency range between 1 GHz and 1 THz, which is a lower frequency range compared to visible light. This makes it useful for certain types of imaging and sensing applications such as non-invasive medical scanning and low-power radar. In these applications, the object to be detected is illuminated with microwave photons that are in an entangled state, and a receiver is used to detect the reflected photons. The receiver must be able to detect the correlation between the entangled photons, this is where linear quadrature measurements comes in, it is a technique that uses a mathematical relationship between the amplitude and phase of the microwave photons to detect the correlation. By using quantum illumination at microwave frequencies, it is possible to detect low-reflectivity objects in environments with high levels of thermal noise.

## entangled fields
Entangled fields are fields of photons that have been generated in such a way that they are connected or correlated in some way, even though they are physically separate. This correlation is a fundamental property of quantum mechanics and is described by the concept of quantum entanglement. Entangled fields can be created through various methods such as parametric down-conversion, where a high energy photon is converted into two lower-energy photons that are entangled. The entangled fields in quantum illumination are used to illuminate a low-reflectivity object in an environment with high levels of noise. When an object is illuminated with entangled fields, the photons that are reflected off the object become entangled with the photons that are received by the detector. By measuring the correlation between the reflected and received photons, it is possible to detect the object even in a noisy environment.

## digital phase-conjugate receiver
A digital phase-conjugate receiver is a type of receiver used in quantum illumination to detect the correlation between the entangled photons that are used to illuminate the object and the photons that are reflected off the object. The receiver is based on the concept of phase conjugation, which is a technique used in optics to produce a wave that is the exact opposite of a given wave. In a digital phase-conjugate receiver, the reflected photons are mixed with a reference beam of entangled photons, and the resulting signal is processed digitally to extract the phase-conjugate component of the signal. The extracted signal is then used to reconstruct the original signal, which allows the receiver to detect the correlation between the reflected and reference photons. The receiver is based on linear quadrature measurements, which is a mathematical relationship between the amplitude and phase of the microwave photons to detect the correlation. The receiver is able to detect the correlation even in the presence of noise, which makes it an important tool for detecting low-reflectivity objects in noisy environments. 

The mathematical operations used can include Fourier transforms, complex conjugation, and digital signal processing. A digital phase-conjugate receiver is based on linear quadrature measurements, which is a mathematical relationship between the amplitude and phase of the microwave photons to detect the correlation. Specifically, the correlation can be expressed by the following equation: 
`C(ω) = ∫ -∞ ∞ A(ω - ω’)A*(ω + ω’)e^(iΦ(ω-ω’))dω’`

Where C(ω) is the correlation between the reference and reflected photons, A(ω) and A*(ω) are the amplitude of the reference and reflected photons respectively, and Φ(ω-ω’) is the phase difference between the two. This equation is used to detect the correlation between the two signals, which is then used to reconstruct the original signal.

As an example, consider a digital phase-conjugate receiver detecting the correlation between two entangled photons with frequencies of ω1 and ω2. The amplitude and phase of the two photons can be expressed as A1(ω1) and A2(ω2), and Φ(ω1-ω2) respectively. Using the equation above, the correlation between the two photons can be calculated as:

C(ω) = ∫ -∞ ∞ A1(ω - ω1)A2*(ω + ω2)e^(iΦ(ω-ω1))dω’

= ∫ -∞ ∞ A1(ω - ω1)A2*(ω + ω2)e^(iΦ(ω1-ω2))dω’

= A1(ω1)A2*(ω2)e^(iΦ(ω1-ω2))

Thus, the correlation between the two photons can be calculated as A1(ω1)A2*(ω2)e^(iΦ(ω1-ω2)). This correlation can then be used to reconstruct the original signal, which allows the receiver to detect the correlation between the reference and reflected photons.

As an example, consider a digital phase-conjugate receiver detecting the correlation between two entangled photons with frequencies of ω1 = 2GHz and ω2 = 3GHz. The amplitude and phase of the two photons can be expressed as A1(ω1) = 1V and A2(ω2) = 0.5V and Φ(ω1-ω2) = -π/2 radians respectively. Using the equation above, the correlation between the two photons can be calculated as:

C(ω) = ∫ -∞ ∞ A1(ω - ω1)A2*(ω + ω2)e^(iΦ(ω-ω1))dω’

= ∫ -∞ ∞ A1(ω - 2GHz)A2*(ω + 3GHz)e^(i(-π/2))dω’

= ∫ -∞ ∞ 1V(ω - 2GHz)(0.5V)(ω + 3GHz)e^(-iπ/2)dω’

= ∫ -∞ ∞ 0.5V(ω2 - 2GHz)(ω + 3GHz)e^(-iπ/2)dω’

= 0.5V(-5GHz)e^(-iπ/2)

= -2.5V

Thus, the correlation between the two photons can be calculated as -2.5V. This correlation can then be used to reconstruct the original signal, which allows the receiver to detect the correlation between the reference and reflected photons.

## Ref
- [1] https://pubmed.ncbi.nlm.nih.gov/32548249/
