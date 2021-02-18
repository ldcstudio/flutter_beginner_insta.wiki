# Overview

If you haven't already, be sure to go checkout: 
* [Getting Started](https://github.com/ldc-studio/flutter_beginner_insta/wiki/Getting-Started)
* [UI Breakdown](https://github.com/ldc-studio/flutter_beginner_insta/wiki/UI-Breakdown)

If you need a little more explanation as to what's going on, checkout the Wiki Walk-through 📹

Course resources can be found [here](https://drive.google.com/drive/u/0/folders/1n7szUDgfhIgOleX4EPMrBAKBpNPO4NyD) 📁

## AppBar

In the first part of this tutorial we'll be coding up the Insta AppBar.

The Widget library shows that the AppBar primarily consists of:
* 📷 Camera Icon
* 🔤 Instagram Text
* ✉️ Send Icon

The Row is used to layout its children Widgets horizontally, and the Container gives the Row access to properties such as height and padding.

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_app_bar.png" width="512" vspace="16">
</p>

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
Firstly, copy and paste the above code into lib/insta-app-bar.dart 📋

### Notes

There are a few things worth highlighting in the above code snippet:

* SafeArea is not a Level 1 Widget (refer to the Challenge below)
* The MainAxisAlignment.spaceBetween property of the Row is used to provide equal space between children Widgets
* The Instagram Logo Image is used instead of a Text to closer align with the screenshot

## Challenge

Understand the following Widgets: [SafeArea](https://api.flutter.dev/flutter/widgets/SafeArea-class.html) | [Container](https://api.flutter.dev/flutter/widgets/Container-class.html) | [Row](https://api.flutter.dev/flutter/widgets/Row-class.html)

Update the _mainAxisAlignment_ property of the Row with the following values and observe the result:
* MainAxisAlignment.start
* MainAxisAlignment.spaceAround
* MainAxisAlignment.end