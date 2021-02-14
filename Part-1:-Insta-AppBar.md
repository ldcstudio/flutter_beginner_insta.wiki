# Overview

If you haven't already, be sure to go checkout both [Getting Started](https://github.com/ldc-studio/flutter_beginner_insta/wiki/Getting-Started) and [UI Breakdown](https://github.com/ldc-studio/flutter_beginner_insta/wiki/UI-Breakdown).

Also, if you need a little more explanation as to what's going on in this Part of the tutorial, checkout the Wiki Walk-through (Coming Soon...).

Course resources can be found [here](https://drive.google.com/drive/u/0/folders/1n7szUDgfhIgOleX4EPMrBAKBpNPO4NyD). 

## AppBar

In the first part of this tutorial we'll be coding up the Insta AppBar.

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_app_bar.png" width="512" vspace="16">
</p>

The Widget library shows that the AppBar really just consists of 2 Icons and a Text Widget. 

The Row is used to layout these 3 Widgets horizontally, and the Container gives the Row access to properties such as height and padding.

### Here's the code:

```javascript
import 'package:flutter/material.dart';

class InstaAppBar extends StatelessWidget {
  final double _appBarHeight = 56.0;

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Container(
        height: _appBarHeight,
        padding: EdgeInsets.all(16.0),
        child: Row(
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: [
            Icon(Icons.camera_alt),
            Image.asset('assets/insta_logo_text.png'),
            Icon(Icons.send)
          ],
        ),
      ),
    );
  }
}
```

The only thing worth highlighting here is the mainAxisAlignment property of the Row Widget.

Setting this property to MainAxisAlignment.spaceBetween simply just provides equal space between its children (Camera Icon, Instagram Text, Send Icon).

Try remove this property and see what happens. 