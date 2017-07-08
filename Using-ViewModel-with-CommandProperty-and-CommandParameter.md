### Using ViewModel with CommandProperty and CommandParameter
- we dont need everytime a new ICommand instance we only sets onces then call it with parameter, it allows call different action.
 ```c#
//command initializer, first parameter is commandName, second is that actionMethod
SetCommand("CustomCmd", CustomCmdMth); 

//call command with commandName, second parameter is that manage the `IsBusy` 
//Property for ActivitiyIndicator and also it works async if sets `True`.
CallCommand("CustomCmd", false);
```
- also we can determine the custom method for any commandAction (we have one restriction, if we use **CallCommand** in constructure there is no restriction but if we use **CallCommand** in other methods **we can not access xaml properties directly**, so we have to use ViewModel for bridge with binding (you can see in sample project) )
 ```c#
    SetCommand("CustomCmd", CustomCmdMth); 
 
 
private void CustomCmdMth()
{
this.Title ="Page Title" //[RESTRCTION] if we need to use like this, 
                         //we must call from CTOR otherwise you will 
                         //get an exception, so we must use GetViewModel<>() like below example

GetViewModel<BaseViewModel>().Title = "Page Title"; //[NO RESTRCTION]
                                                    //every Page has default ViewModel 
                                                    //which is derived from `BaseViewModel`

//it can be works async if set TRUE,  CallCommand("CustomCmd", True);
}
 ```
 
 - or we can use in xaml, do not forget every CustomContentPage and CustomContentView are already binded with BaseViewModel if you not use custom ViewModel
 ```c#
 //CommandParameter="CustomCmd,true"  
 //before comma: commandName,
 //after comma: whether use IsBusy or not (optional)
 <Button x:Name="BtnCallCmd" 
        Text="Call Command" 
        Command="{Binding Commands}" 
        CommandParameter="CustomCmd,true">
</Button>
 ```


# Accessibility
```c#
        
        public override void OnPullToRefresh()
        {
            //also you can call sub-control's Command (suppose that SettingsUserView1 is a CustomContentView)
            SettingsUserView1.CallCommand("OnLoadProfile", true);
        }
```