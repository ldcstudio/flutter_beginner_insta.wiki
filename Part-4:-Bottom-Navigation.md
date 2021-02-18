# Overview

Congrats on making it to the final Part of the Flutter Beginner Insta tutorial 🍾 🥳  

In **Part 4** we will be building the _Instagram Bottom Navigation Section_. 

If you need a little more explanation as to what's going on, checkout the Wiki Walk-through 📹

Course resources can be found [here](https://drive.google.com/drive/u/0/folders/1n7szUDgfhIgOleX4EPMrBAKBpNPO4NyD) 📁

## Bottom Navigation

The Widget library shows that the Bottom Navigation Section primarily consists of a Row with 5 Icons.

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_bottom_navigation.png" width="512" vspace="16">
</p>

### Here's the code:

```javascript
import 'package:flutter/material.dart';

class InstaBottomNavigation extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.symmetric(
        horizontal: 24.0,
        vertical: 16.0,
      ),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Icon(Icons.home_filled),
          Icon(Icons.search),
          Icon(Icons.add_circle_outline),
          Icon(Icons.favorite_border),
          Icon(Icons.person_outline),
        ],
      ),
    );
  }
}
```

Copy and paste the above code into lib/insta-bottom-navigation.dart 📋