Welcome to the droidicon wiki!
<h1>1.Install</h1>
<h1>2.Setup</h1>
Add this ```xmlns:droidicon="http://schemas.android.com/apk/res-auto"``` to the top of your xml layout file. 
Here is an example:
```
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:droidicon="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="4dp" >
```

# Premade Badges
Premade badges can be added to your layout like this:
```<com.thedazzler.droidicon.badges.FacebookDroidiconBadge
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:layout_marginRight="4dp"
                    />

                <com.thedazzler.droidicon.badges.VimeoDroidiconBadge
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:layout_marginRight="4dp"
                    />

                <com.thedazzler.droidicon.badges.SpotifyDroidiconBadge
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:layout_marginRight="4dp"
                    />
```


