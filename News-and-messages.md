Messages page shows all important (and less important) messages your faction has received. These will detail events of previous turn and should be reviewed closely before giving new orders.

[[img/messages.png]]

# Linking

Note that many of the news have links in them. These can be used to quickly move to view more details regarding to matter of news. For example, if a new planet has been discovered, the news article will have a handy link that can be used to quickly view planet information.

# User news

On the right side of the screen there's section where players can write their own messages. These are delivered to all members of the faction. Before submitting their message, player have to select accompanying icon from the list shown below the message box.

# API

Following end points are used:

* /api/message
* /api/message/#NewsId
* /api/icon

# Icons

Link to the icon that should be used while displaying a specific news article is returned for each article in `icon` field.

`/api/icon` end point can be used to retrieve a list of all icons that can be used for user submitted news. They are returned as list of two element lists, where first element is unique name of the icon and second is link to the actual image.

# Database

News are stored in `News` table. As each news article contain different kind of information, they're serialized into JSON before saving and stored in `content` column.