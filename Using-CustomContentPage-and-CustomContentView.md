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
    public MainPage(bool navigationBar, object bindingContextData) : base(navigationBar, bindingContextData)
    {
        InitializeComponent();
    }
}