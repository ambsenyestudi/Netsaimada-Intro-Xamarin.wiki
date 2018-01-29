## Servicios en MVVM 

Como hemos visto hasta ahora, tenemos una vista agnóstica de funcionalidad, que solo representa, luego tenemos un Viewmodel que notifica a la vista los cambios que recibe, por último, nos queda ver el Servicio que es el tipo de elemento que engloba una funcionalidad determinada.

El caso mas claro es cuando queremos navegar a una página concreta. Para ello necesitaremos hacer una abstracción más y crear un tipo de ViewModel del que heredarán los demás para poder tener acceso al servicio.

Por tanto acabaremos con un buen número de vistas Dummy por la cuales podremos navegar.

### Estructura de un servicio

Tal y como venimos haciendo, crearemos una carpeta Services para albergar nuestros servicios y en ella empezaremos pos nuestro servicio mas imporatante, el Servicio de navegación.

Nuestro servicio de navegación organizará en un diccionario todas las vistas necesarias y les darás (si fuera necesario su contexto de datos), ya no asignaremos el contexto de datos desde el codebehind de nuestras vistas.

Navigation Service

En este servicio necesitaremos una la NavigationPage (un tipo de page de Xamarin forms que permite la navegación).

[Tipos de Navegación en Xamarin Forms](https://developer.xamarin.com/guides/xamarin-forms/application-fundamentals/navigation/)

Dicha NavigationPAge debes asignarse a la propiedad MainPage de nuestra App

Super importante nuestra ApplicationResource tiene que tener un [ResourceDictionary](https://developer.xamarin.com/guides/xamarin-forms/xaml/resource-dictionaries/)