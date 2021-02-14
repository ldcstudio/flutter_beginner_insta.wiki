# Overview

Congratulations on making it to Part 4.

In Part 3 we will be building the Insta Post Section, hopefully using largely familiar Widgets to you by now. 

If you need to refresh your memory on any of the Widgets used in this lesson, refer to the course resources or Flutter API Docs.

## Post

Firstly let's take a look at the Widget library defined for the Insta Post.

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_app_bar.png" width="512" vspace="16">
</p>

The only difference here is that the Container is only wrapped around the Row and not the Image. 

Taking a close look at the Insta Post UI, it's clear that the Row requires some padding around the edges whereas the Image does not. 

Recall that the Container Widget is used to provide padding and therefore is not needed for the Image.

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

Another method has been used, similar to Part 2: Insta Stories, too build the profile picture and username of the Row Widget. 

The main reason for doing this is to improve the readability of the code. 

Also, in order to be able to reuse the Insta Post Widget in our app, there are 3 inputs required of profileAsset, postAsset, and username. 

profileAsset is the name of the profile picture.

postAsset is the name of the post picture. 

username is the person who created the post.

To see this in action, let's take a look at where this Section is referenced in main.dart.

```javascript
InstaPost(
  profileAsset: 'benjeeman.jpg',
  postAsset: 'chaseemmons_post.jpg',
  username: 'Benjeeman',
),
```

Using input parameters to facilitate code reuse is fairly common across coding languages. 

Checkout the Wiki Walk-through to learn more (Coming Soon...).