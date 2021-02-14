# Overview

Welcome to the final Part 4: Insta Bottom Navigation. 

Depending on how confident you're feeling with the content so far, why not try to challenge yourself to complete this Section before looking at the solution?

Here's a link to view a list of the available material icons in Flutter.

I promise it's not too difficult - don't overthink it! 

## Bottom Navigation

As always, let's first take a look at the Widget library.

<p align="center">
    <img src="https://github.com/ldc-studio/flutter_beginner_insta/blob/main/wiki/insta_bottom_navigation.png" width="512" vspace="16">
</p>

There are 5 icons, each equally spaced horizontally along the screen with a padding around each edge of the Row. 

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

The only tricky thing here is knowing which Icons to use. 

That's all there is too it. 

## Conclusion

I hope this tutorial was easy to follow and that you got how easy it can be to learn, design, and create beautiful apps in Flutter.

Let me know how you found this tutorial here. I'll be reading and incorporating all feedback!!