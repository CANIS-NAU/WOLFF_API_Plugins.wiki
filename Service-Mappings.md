
| Service       | Method         | Args                                 |
| ------------- |:--------------:| ------------------------------------:|
|  etsy         | create_listing | quantity                             |
|               |                | title                                |
|               |                | description                          |
|               |                | who_made                             |
|               |                | is_supply                            |
|               |                | when_made                            |
|               |                | description                          |
|               |                | who_made                             |
|               |                | shipping_template_id                 |
|               |:--------------:| ------------------------------------:|
|               | gubo           | user_id                              |
|               |:--------------:| ------------------------------------:|
|               | etsy_hook      | METHODS:                             |
|               |                | [create_listing, gubo]               |
| ------------- |:--------------:| ------------------------------------:|
|  tumblr       | get_info       | blog_id                              |
|               |:--------------:| ------------------------------------:|
|               | post_blog      | blog_id                              |
|               |                | type                                 |
|               |                | body                                 |
|               |                | title                                |
|               |:--------------:| ------------------------------------:|
|               | get_following  | blog_id                              |
|               |:--------------:| ------------------------------------:|
|               | tumblr_hook    | METHODS:                             |
|               |                | [get_info, post_blog, get_following] |
| ------------- |:--------------:| ------------------------------------:|



Add sizes to arguments based on the API documentation
Add link to API documentation here
