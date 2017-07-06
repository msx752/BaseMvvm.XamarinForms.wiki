### PullToRefresh Feature
 - thanks to **jamesmontemagno** for this feature, i only changed a few codes for implement to my Library,so now it calls `command.Execute("OnPullToRefresh");` you do not need to determine a command for this.
  ```c#
// implementation is same with original library but RefreshCommand only should be "{Binding Commands}", 
// in short this is static value for every CommnandProperty
   <layouts:PullToRefreshLayout
        IsPullToRefreshEnabled="True"
        RefreshCommand="{Binding Commands}"
        IsRefreshing="{Binding IsBusy}"
        RefreshColor="Blue">
        //stacklayout etc..
</layouts:PullToRefreshLayout>
  ```
  - then we can handling it in code base, only override **the OnPullToRefresh** method,(IsBusy property is auto changing)
```c#
 public override void OnPullToRefresh()
 {
        GetViewModel<BaseViewModel>().Title = "pulled and refreshed the page";
        //we dont have any IsBusy changer in this scope, it is automatic
 }
```