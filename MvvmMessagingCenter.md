### MvvmMessagingCenter
  - extend of MessagingCenter for **the BaseMvvm.XamarinForms**, it must be use for using below methods.
  
   #### Init()
   - this method initializer for **the ICustomLayout** `(CustomContentPage and CustomContentView)` and also you don not need to use this method (it works automatically).
   
   #### role of OnAppearing()
   - this method controls the CurrentPage which derived from CustomContentPage or CustomContentView, so it works when created a new instance of ICustomLayout or changed the display page (same as xamarin.forms.dll) therefore it changes the current page for MessagingCenter senders. (it works automatically no need to override)
   
   #### SubcribeIncomingEvent()
   - same as `MessagingCenter.Subcribe()` but little bit changed version, it can be use for every event **except ThrowingException** we can use it for different handler. (in short subcriber of **OnIncomingEvents()** method)
```c#
//most common determining place is CTOR
//this:> subcriber page (it will be change every page action, so it is dynamic)
//string:> name of Message (same as MessagingCenter)
MvvmMessagingCenter.SubcribeIncomingEvent(this, "testMessage");
```

   #### SendIncomingEvent()
   - send event data to Page which is derived from ICustomLayout
```c#
MvvmMessagingCenter.SendIncomingEvent(this, "testMessage", new { userName = "mustafa" });
```

   ##### About MvvmMessagingCenterEventArgs
   - **MessageId Property** is same as Message of Sender
   - **Event Property** object type variable
   - **Cast<>() Method** caster of **Event Property**
   
   #### OnIncomingEvents()
   - handler of **SendIncomingEvent()**
```c#
public override void OnIncomingEvents(ICustomLayout sender, 
                         MvvmMessagingCenterEventArgs args)
{
object obj = args.Cast<object>(); //custom caster, whatevery you want, you can cast
DisplayAlert("AnyEvent1", args.MessageId + " " + obj.ToString(), "OK");
```
   
   
   #### SendException()
   - send exception to currentPage or differentPage which is derived from ICustomLayout
   ```c#            
try
{
    throw new Exception("redirected custom exception to another page!!!");
}
catch (Exception exception)
{
    //subcriber is auto change to currentPage...
    MvvmMessagingCenter.SendException(this, exception); 
    
    //also you can send this error to different page
    //only call new page after SendException method it can auto redirect to new page 
    //no need to use constructure paramater only override OnException() method :))
    await Navigation.PushAsync(new ExceptionPage());
}
   ```
 
   #### OnException()
   - handler of **SendException()**
```c#     
public override void OnException(object sender, Exception exception)
{
    DisplayAlert("exception", exception.Message, "OK");
}
```