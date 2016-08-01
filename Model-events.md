
```C#
public class Announcement : SPModel {
    protected override void OnUpdating(SPModelEventArgs e) {
        base.OnUpdating(e);
        if (this.Description != ((Announcement)e.OriginalValue).Description) {
             // do something
        }
    }
}
```
