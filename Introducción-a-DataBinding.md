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

## ViewModel
Como sabemos en MVVM la vista es agnostica de funcionalidad, así que necesitaremos un modelo para que esta reciba cambios.
Sigamos organizando nuestro proyecto y creemos la carpeta ViewModels

Como Ahora quedemos Editar un Gasto, crearemos una clase que herede de BindableObject ara dicho cometido.

_De nuevo es cuestión de gusto pero yo llamaré EditExpenseViewModel_

Lo único que nos hace falta es crear un campo Bindable, por tanto crearemos un campo del tipo del modelo lo inicializaremos en el constructor de la vista y ya lo tendremos listo

Adicionalmente solo necesitaremos un comando que notifique los cambios en el model para que la vista actualize el enlace.

_Un **Command** no es mas que un metodo normal que no devulve nada y **enlazado a un botón**, se dispara al clicarlo._

Ejemplo de EditExpenseViewModel

![Edit expense](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/02EditExpanseViewModel.PNG)

## Enlazamos la vista y ya funciona todo

En el archivo de la vista .xaml.cs, dentro del constructor hay que inicializar el dataContext.
Esto no es muy correcto a nivel organizativo pero por propósitos didácticos de momento lo haremos así

![BindingContext](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/03InicializarBindingContextEditExpenseView.PNG)

Ahora tenemos que crear una vista con dos tipos Enlace a datos:
1. OneWay (por defecto) solo lectura
2. TwoWay lectura y escritura

Para ello necesitaremos dos juegos de datos que representen los campos del modelo, uno para representar el modelo actual

![ExpenseUIModel](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/05EditExpenseLayout01.png)


El siguiente juego de campos para modificación del modelo actual y un botón que tiene enlazado el comando para actualizar los Labels del modelo actual


![EditExpenseUIModel](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/06EditExpenseLayout02.png)

Vemos que en las anteriores capturas se refleja el modelo por defecto que creamos en el viewmodel. Para que eso pase tenemos que enlazar los campos en el XAML de la vista.

## Binding declarativos en nuestro XAML

Un Binding declarativo sucede en una propiedad expuesta por un control, por ejemplo en un Label la propiead text. Dentro de la definición de Binding tenemos que hacer referencia a un elemento o a una propiedad de un elemento.
Para un elemento podemos ver el ejemplo de un comando

`<Button Text="Update" Command="{Binding UpdateCommand}"/>` 

Para ver una propiedad de un elemento podemos ver por ejemplo un Label que se enlaza a un campo del la Propiedad Expense de nuestro ViewModel que a su vez es de tipo ExpenseModel

`<Label Text="{Binding Expense.Company}"/>`

Vemoms que simplemente se compone de la estructura PropiedadDelControl = "{Binding NuestroElemento}"

Hecho esto para todos los Labels, Entries y Botón correspondiente de la vista, ya tenemos una vist enlazada que actualiza sus campos al apretar el botón update

[Mas información sobre databinding](https://developer.xamarin.com/guides/xamarin-forms/xaml/xaml-basics/data_binding_basics/)