# Overview

Congrats on making it to **Part 3** 👍 

In **Part 3** we will be building the _Instagram Post Section_. 

If you need a little more explanation as to what's going on, checkout the Wiki Walk-through 📹

Course resources can be found [here](https://drive.google.com/drive/u/0/folders/1n7szUDgfhIgOleX4EPMrBAKBpNPO4NyD) 📁

## Post

The Widget library shows that the Post Section primarily consists of a Row and an Image, where the Row consists of:

* 👬 Profile Image
* 🔤 Username Text
* ➖ Menu Icon

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_post.png" width="512" vspace="16">
</p>

### Notes

There are a few things worth highlighting in the Widget library above:

* The Row provides equal spacing between the Profile, Username and the Icon

* The Post Image does not require any padding as it must stretch to be the complete width of the UI; and therefore

* The Container is only wrapped around the Row, not the Image

### Here's the code:

```javascript
import 'package:flutter/material.dart';

class InstaPost extends StatelessWidget {
  final String profileAsset;
  final String postAsset;
  final String username;

  InstaPost({this.profileAsset, this.postAsset, this.username});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(
          padding: EdgeInsets.all(16.0),
          child: Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              _buildProfileUsername(),
              Icon(Icons.more_horiz),
            ],
          ),
        ),
        Image.asset('assets/' + postAsset),
      ],
    );
  }

  Row _buildProfileUsername() {
    return Row(
      children: [
        CircleAvatar(
          backgroundImage: AssetImage('assets/' + profileAsset),
          radius: 16.0,
        ),
        SizedBox(width: 8.0),
        Text(
          username,
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
      ],
    );
  }
}
```

Firstly, copy and paste the above code into lib/insta-post.dart 📋

### Notes

There are a few things worth highlighting in the above code snippet:

* The __buildProfileUsername()_ method improves readability by simplifying the code for the main build method

* To facilitate code reuse, the Insta Post Widget requires 3 input Strings for:

  * _profileAsset_: Profile picture name

  * _postAsset_: Post picture name

  * _username_: Name of the user

To see this in action, let's look at where the Insta Post Section is used in main.dart.

```javascript
InstaPost(
  profileAsset: 'benjeeman.jpg',
  postAsset: 'chaseemmons_post.jpg',
  username: 'Benjeeman',
),
```