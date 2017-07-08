# ChangeMainPage Feature
- this method is about permanently changing the mainpage but it has issue so not good work.
```c#

private async void BtnSetMain_Clicked(object sender, EventArgs e)
{
     //extend method of ICustomLayout
     await this.ChangeMainPage(new SetMainPage());
}
```