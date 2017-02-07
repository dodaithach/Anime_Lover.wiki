# Problems I met while coding and solution

#### 1. CardView elevation not showing
**Solution:** Adding these line to your CardView
```xml
xmlns:card_view="http://schemas.android.com/apk/res-auto"
card_view:cardUseCompatPadding="true"
card_view:cardElevation="3dp"
card_view:cardCornerRadius="3dp"
```
**Ref:** [stackoverflow](http://stackoverflow.com/questions/26997109/setting-elevation-in-xml-on-appcompat-cardview-on-android-5-0)

#### 2. Spinner dropdown fullscreen
**Solution:**
**Ref:** [stackoverflow](http://stackoverflow.com/questions/20597584/how-to-limit-the-height-of-spinner-drop-down-view-in-android)