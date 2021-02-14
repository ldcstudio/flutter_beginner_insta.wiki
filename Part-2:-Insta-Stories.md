# Overview

Welcome to Part 2 of the Flutter Beginner Insta tutorial. 

Hopefully things are making sense and you're starting to gain momentum on your journey to learn Flutter. 

Remember there's always the video explanation if the Wiki is too brief (Coming Soon...). Enjoy!

## Stories

Let's first take a moment to look at the Widget Library.

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_stories.png" width="512" vspace="16">
</p>

You'll notice in the 2nd Row Widget, due to the repetition of Insta Story, the Widget has only been broken down once. 

This handy abstraction saves us from having to copy out the Widgets for Insta Story every time - just do it once. 

Similar to the Insta AppBar, the mainAxisAlignment.SpaceBetween property of the Row can be used to separate its' children Widgets equally in the available space.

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

The main difference here is the _buildInstaStory() method, which if you are new to coding, might seem a little foreign. 

All you have to take away is that by creating _buildInstaStory(), we only have to define the Insta Story Widget once! 

Let's take a closer look: 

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

The only 2 things that are unique each time the Widget is used are the profile picture and the username - so we just define those 2 things each time we use it. 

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

Also, by now you've probably noticed the use of the Widgets SizedBox and CircleAvatar and be thinking "Huh, these aren't Level 1 Widgets"? 

I recommend either watching the video explanation, or just clicking on the hyperlinks above and reading up on them using the Flutter API Docs. 

You've just got to trust me when I say using these Widgets greatly simplifies the alternative of using Containers. 

If you are ready, head on over to Part 3: Insta Post.