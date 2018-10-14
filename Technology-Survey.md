## Unity vs. HTML/CSS/JavaScript
Unity was explored as a platform that could assist with text recognition and barcode scanning...

## Twitter Feed as Database vs. Hardcoded Posts
Instead of using a database to store posts, it was suggested to us to use a Twitter feed to being able to create posts and display them on our application. This was explored and can be seen in Figures 1 and 2 below. 
![figure 1](https://i.imgur.com/fuFqmP7.png)
Figure 1: Twitter feed disguised as posts on DigiLit.
![figure 2](https://i.imgur.com/uzGdqSj.png)
Figure 2: Actual twitter feed with overlaid image removed.

This issue with embedding the Twitter feed was that Twitter only allows embedding of a feed, including all widgets for liking, profile information, sharing etc. This was an issue for our application as the posts were not going to be created by one account, and would have a different interface for likes and profile information than Twitter's UI. 
Due to this, a different approach was taken by creating the posts as divs in Html so that they could be easily transferred between sections on the screen (Figure 3). This did mean the final prototype would have to be somewhat 'smoke in mirrors', however we felt that this was the best way to approach the prototype. A new interface was also adopted based on user insights.

![figure 3](https://i.imgur.com/fWQHfAq.png)
Figure 3: Hardcoded posts.


 