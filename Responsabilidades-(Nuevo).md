### Responsabilidades de componentes

Cambios: Se eliminan los services.

---

**Backend**

Modelo: Contiene el comportamiento principal del negocio y conoce con quién se relaciona.
Controller: Recibe los parámetros de la vista y actualiza o lleva la acción necesaria para persistir los datos. Es el encargado de la transaccionalidad.
Factory: Crea objectos para ser usados en los test.

**Frontend**

Modelo: Contiene el comportamiento necesario para ser usado en la vista, así se evita hacer request por cada acción. Encapsula un Resource, de esta forma el modelo tiene métodos para realizar los request al controller.
Controller: Realiza las operaciones en la vista, tales como comportamiento al clickear un botón o bindear objetos.