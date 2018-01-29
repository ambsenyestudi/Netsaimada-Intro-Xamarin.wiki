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




