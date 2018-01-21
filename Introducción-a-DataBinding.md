## El enlace a datos
Xamarin Forms tiene soporte nativo para MVVM, así que no hace falta que importemos frameworks externos para trabajar con este patrón. Para las notificaciones usaremos una clase del Xamarin.Forms llamad Bindable Object que nos notificará los cambios.
### Empecemos desde abajo
Como estamos creando una aplicación para control de gastos, vamos a empezar por lo mas básico, por el tipo de datos en que queremos modelar nuestros gastos. Dicho de otra manera, vamos a crear un modelo.

Para acometer esta tarea, crearnos una carpeta Models en nuestro proyecto y ahí generaremos una clase POCO con los siguientes campos:
Company
Description
Amount
Date 
Receipt

_Es cuestión de gustos pero yo lo voy a llamar ExpenseModel_
