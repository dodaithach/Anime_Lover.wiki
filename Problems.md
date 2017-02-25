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
```java
Spinner spinner = (Spinner) findViewById(R.id.spinner);
try {
    Field popup = Spinner.class.getDeclaredField("mPopup");
    popup.setAccessible(true);

    // Get private mPopup member variable and try cast to ListPopupWindow
    android.widget.ListPopupWindow popupWindow = (android.widget.ListPopupWindow) popup.get(spinner);

    // Set popupWindow height to 500px
    popupWindow.setHeight(500);
}
catch (NoClassDefFoundError | ClassCastException | NoSuchFieldException | IllegalAccessException e) {
   // silently fail...
}
```
**Ref:** [stackoverflow](http://stackoverflow.com/questions/20597584/how-to-limit-the-height-of-spinner-drop-down-view-in-android)

#### 3. Some items in RecyclerView miss title and views
**Solution:** Because Picasso load image asynchronously, it will use xml attribute for this image view (height: match-parent). We need to edit this attribute.
```xml
<ImageView
    android:id="@+id/main_recycler_item_thumbnail"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_weight="1"
    android:layout_centerVertical="true"
    android:scaleType="centerCrop"
    android:background="#32212121"
    android:src="@drawable/tmp"/>
```

#### 4. Cannot play large videos
**Solution:** Because the server I use to get video url points to a GoogleVideo repository, and this repository return a redirector url which VideoView can not play. I decide to build my own [Nodejs server](https://github.com/dodaithach/Anime_Lover_Server) to get video url.

#### 5. Get stuck with immersive mode
**Describe:** System status bar and navigator auto show when I touch the screen (they must show when I swipe inward), and they they do not hide.

**Solution:** The problem here is that I misunderstand some flags. After going through [Google Developer](https://developer.android.com/training/system-ui/immersive.html) and [DevBytes](https://www.youtube.com/watch?v=cBi8fjv90E4), I solve my problem.