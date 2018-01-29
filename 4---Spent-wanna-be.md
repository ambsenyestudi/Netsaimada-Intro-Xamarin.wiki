Para la vista de NewExpenseView
Hemos repetido lo mismo que el de edición. 
En el viewModel tenemos una propiedad tipo ExpenseModel y enlazamos todos sus propiedades a los Entry en que vamos a escribir. Para poder operar en la vista hemos hecho un botón reset (borra todos los campos) y un botón Save que guarda a través del servicio de datos. Ambos tienes sus respectivos comandos enlazado a los botones
Como apunte ya que teníamos una Commando Reset, me ha parecido que al resetare el Date fuera la fecha y hora actual.

![Commands and Dates](https://github.com/ambsenyestudi/Netsaimada-Intro-Xamarin/blob/master/ImageFigures/NewExpense%20ResetCommand.PNG)

He tenido que usar el MessagingCenter en el Notifiction Service en dos ocasiones
1. Para propagar el evento NavigationPage_Pushed
2. Para enviare el model seleccionado desde la vista de lista para editarlo

Para Navigation pushed la estrucutra es por defecto


`//Desde el origien NavigationService`

`MessagingCenter.Send(this, "Page pushed");`

`//En el receptor este caso ExpenseSummaryViewModel`

`MessagingCenter.Subscribe<NavigationService>(this, "Page pushed",(obj)=> GetExpensesCommand.Execute(null));`

Ahora veamos lo miso con parelametros

``//Desde el origien NavigationService``

``Type type = parameter.GetType();``
                
``string typeName = type.ToString().Split('.').Last();``

``MessagingCenter.Send(this, typeName, parameter);``

``//En el receptor este caso ExpenseSummaryViewModel``

``MessagingCenter.Subscribe<NavigationService, object>(this, "ExpenseModel", (sender, param) => updateExpense(param));``




