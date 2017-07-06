### Using View with CustomContentPage and CustomContentView
- just change **ContentPage** to **CustomContentPage** or **CustomContentView**

```c#

[XamlCompilation(XamlCompilationOptions.Compile)]
public partial class MainPage : CustomContentPage // or CustomContentView
{
    public MainPage() : base() 
    {
        InitializeComponent();
    }
    //or
    public MainPage(bool navigationBar) : base(navigationBar) // show/hide navigationBar
    {
        InitializeComponent();
    }
    //or
    //show/hide navigationBar AND sets ViewModel to bindingContext (default ViewModel is BaseViewModel)
    public MainPage(bool navigationBar, object bindingContextData)
        : base(navigationBar, bindingContextData)
    {
        InitializeComponent();
    }
}
```
- and xaml side
 ```c#
 <views:CustomContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:SampleApp"
             xmlns:views="clr-namespace:BaseMvvm.XamarinForms.Views;assembly=BaseMvvm.XamarinForms"
             x:Class="SampleApp.Views.MainPage">
  <views:CustomContentPage.Content>
    //stacklayout etc..
  </views:CustomContentPage.Content>
</views:CustomContentPage>
 ```