# Fluencia y barrido de pulsos láser sobre una superficie de vidrio (RV07)

Proyecto independiente de simulación relacionado con RV07, Prácticas de Verano 2027 de la Universidad de Chile.

Me interesó estudiar cómo cambia la distribución de energía de un pulso láser al variar su energía y cómo influye la velocidad de barrido en la superposición espacial de los pulsos. Utilicé un perfil gaussiano, comprobé el diámetro que supera un umbral de referencia y comparé tres velocidades de escritura.

[Leer el cuaderno completo](RV07_Microfabricacion_laser.ipynb)

[Abrir y ejecutar en Google Colab](https://colab.research.google.com/github/PhysicsLH/rv07-microfabricacion-laser/blob/main/RV07_Microfabricacion_laser.ipynb)

## Resultados

![Perfiles de fluencia](01_perfiles_fluencia.png)

![Comprobación del diámetro](02_comprobacion_diametro.png)

![Barrido de pulsos](03_barrido_pulsos.png)

Con un pulso de 6 µJ y un radio de haz de 10 µm, la fluencia central calculada fue de 3.820 J/cm². Para el umbral ilustrativo de 1.5 J/cm², el diámetro fue de 13.673 µm. En el barrido, reducir la velocidad de 10 a 2.5 mm/s cambió la separación entre pulsos de 10 a 2.5 µm, manteniendo una frecuencia de 1000 Hz.

