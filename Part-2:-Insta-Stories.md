# Overview

Welcome to **Part 2** 👍

Hopefully things are starting to make sense, and you're gaining momentum on your journey to learn Flutter. 

If you need a little more explanation as to what's going on, checkout the Wiki Walk-through 📹

Course resources can be found [here](https://drive.google.com/drive/u/0/folders/1n7szUDgfhIgOleX4EPMrBAKBpNPO4NyD) 📁

## Stories

The Widget library shows that the Stories Section primarily consists of 2 Rows:

Row 1️⃣
* 🔤 "**Stories**" Text
* 🔤 "**Watch All**" Text

Row 2️⃣
* Insta Stories:
  * 👬 Profile Image
  * 🔤 Username Text

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_stories.png" width="512" vspace="16">
</p>

### Notes

There are a few things worth highlighting in the Widget library above:

* Row 1️⃣ provides equal space between Text Widgets
* Row 2️⃣ only defines the Insta Story once

### Here's the code:

```javascript
import 'package:flutter/material.dart';

class InstaStories extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.symmetric(
        horizontal: 16.0,
        vertical: 8.0,
      ),
      child: Column(
        children: [
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              Text(
                'Stories',
                style: TextStyle(fontWeight: FontWeight.bold),
              ),
              Text(
                '▶ Watch All',
                style: TextStyle(fontWeight: FontWeight.bold),
              ),
            ],
          ),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              _buildInstaStory(
                profileAsset: 'assets/benjeeman.jpg',
                title: 'Your Story',
              ),
              _buildInstaStory(
                profileAsset: 'assets/huseyintopcu.jpg',
                title: 'huseyintopcu',
              ),
              _buildInstaStory(
                profileAsset: 'assets/botanicalnature.jpg',
                title: 'botanicalnature',
              ),
              _buildInstaStory(
                profileAsset: 'assets/empproductions.jpg',
                title: 'empproduct',
              ),
            ],
          ),
        ],
      ),
    );
  }

  Container _buildInstaStory({String profileAsset, String title}) {
    return Container(
      padding: EdgeInsets.symmetric(vertical: 8.0),
      child: Column(
        children: [
          CircleAvatar(
            backgroundImage: AssetImage(profileAsset),
            radius: 32.0,
          ),
          SizedBox(height: 6.0),
          Text(title),
        ],
      ),
    );
  }
}
```

Firstly, copy and paste the above code into lib/insta-stories.dart 📋

### Notes

There are a few things worth highlighting in the above code snippet:

* This code snippet is a lot longer than Part 1 😞 
* The __buildInstaStory()_ method is used to build the Insta Story, as seen in the Widget library
* Each Insta Story has a unique Username Text and Profile Image

```javascript
Container _buildInstaStory({String profileAsset, String title}) {
  return Container(
    padding: EdgeInsets.symmetric(vertical: 8.0),
    child: Column(
      children: [
        CircleAvatar(
          backgroundImage: AssetImage(profileAsset),
          radius: 32.0,
        ),
        SizedBox(height: 6.0),
        Text(title),
      ],
    ),
  );
}
```

Therefore, we need to provide a unique Username and Profile Image for each User Story

```javascript
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween,
  children: [
    _buildInstaStory(
      profileAsset: 'assets/benjeeman.jpg',
      title: 'Your Story',
    ),
    _buildInstaStory(
      profileAsset: 'assets/huseyintopcu.jpg',
      title: 'huseyintopcu',
    ),
    _buildInstaStory(
      profileAsset: 'assets/botanicalnature.jpg',
      title: 'botanicalnature',
    ),
    _buildInstaStory(
      profileAsset: 'assets/empproductions.jpg',
      title: 'empproduct',
    ),
  ],
),
```

## Challenge

Understand the following Widgets: [SizedBox](https://api.flutter.dev/flutter/widgets/SizedBox-class.html) | [CircleAvatar](https://api.flutter.dev/flutter/material/CircleAvatar-class.html)