### Cambios en la arquitectura

Se realizaron algunos cambios. Ellos son:

* En el frontend, el Dentist ya no delega en un Dentist service, sino que encapsula un resource, el cual sirve para realizar las mismas acciones
* Al hacer (por ejemplo) _update_, el DentistController en el backend recibe los parámetros y es quién crea al Dentist. Y por cascada, a los demás objetos necesarios.


[Link a la imagen](https://raw.githubusercontent.com/alejandrosobko/UNQ-TIP-Padron/master/app/assets/images/doc/2(2).png)

![](https://raw.githubusercontent.com/alejandrosobko/UNQ-TIP-Padron/master/app/assets/images/doc/2(2).png)