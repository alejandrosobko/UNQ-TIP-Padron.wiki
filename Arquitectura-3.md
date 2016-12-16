### Cambios en la arquitectura

Nuevo:

* El Dentist ya no tiene un WorkCalendar, sino que tiene varios Institute, y éste último tiene un WorkCalendar.
* Al guardar los horarios de atención, el resource Institute que se está modificando hace un PUT al InstitutesController para pasarle los cambios.

[Primer imagen](https://github.com/alejandrosobko/UNQ-TIP-Padron/blob/master/app/assets/images/doc/arq_3.png?raw=true)

[Segunda imagen](https://github.com/alejandrosobko/UNQ-TIP-Padron/blob/master/app/assets/images/doc/arq_3(2).png?raw=true)

![First image](https://github.com/alejandrosobko/UNQ-TIP-Padron/blob/master/app/assets/images/doc/arq_3.png?raw=true)

![Second image](https://github.com/alejandrosobko/UNQ-TIP-Padron/blob/master/app/assets/images/doc/arq_3(2).png?raw=true)