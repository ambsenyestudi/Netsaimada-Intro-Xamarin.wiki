## Controles

Para este demos necesitamos pocos, veamos cuales son

### Tipos de controles de esta demos
Estos son controles de Xamarin Forms

1. Label 
2. Entry 
3. Button

**Label**: Este es un control que principalmente contiene texto. Si habéis usado WPF alguna vez se parece mas al TextBlock.
[Definición Label](https://developer.xamarin.com/guides/xamarin-forms/user-interface/text/label/)

**Entry**: Este control es una entrada de texto. Si habéis usado WPF lo conoceréis como TextBox.
[Definición Entry](https://developer.xamarin.com/guides/xamarin-forms/user-interface/text/entry/)

**Button**: este es el archiconocido botón. 
[Definición boton](https://developer.xamarin.com/api/type/Xamarin.Forms.Button/)

_Estos tres controles tienen un atributo **Text** donde podéis introducir el texto deseado_

### Tipos de layout de esta demo
Estos son los tipos de layout usado en esta demo

1. StackLayout
2. Grid

**StackLayout**: Es un Layout tipo pila, todos los elemento hijos ocupan el mínimo espacio posible dentro de este Layout y muestran un debajo de otro por orden de definición en el XAML

_Si cambiamos las **VerticalOptions** o **HorizontalOptions** podemos conseguir resultados diferentes_ 
[Definición Horizontal Options](https://developer.xamarin.com/api/property/Xamarin.Forms.View.HorizontalOptions/)

**Grid**: Éste Layout permite la definición de filas y columnas para organizar nuestro espacio, para ello hay que hacer una definición de columna o fila. Los elemento hijo acceden a una propiedad tipo Grid.Row o Grid.Column que contiene un indice que indican en que columna i/o fila van.

[Definición de Layouts](https://developer.xamarin.com/guides/xamarin-forms/user-interface/controls/layouts/)

### Ejemplos

Veamos ahora unos ejemplos de XAML con su UI

El ejemplo de UI combinando los dos Layouts

![UILayouts](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/04UILayouts.png)

Aquí el código XAML para StackLayout

![Stackpanel](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/00StackLayour.PNG)

Aquí el código XAML para Grid

![Grid](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/01Grid.PNG)