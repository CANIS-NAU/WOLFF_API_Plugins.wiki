
| Service       | Method           | Args                                 | Size          | Type                 |
| ------------- |:---------------- | :------------------------------------| :------------ | :------------------- |
|  **etsy**     | `create_listing` | quantity                             |               | int                  |       
|               |                  | title                                |               | string               | 
|               |                  | description                          |               | text                 | 
|               |                  | who_made                             |               | enum                 | 
|               |                  | is_supply                            |               | boolean              | 
|               |                  | when_made                            |               | enum                 | 
|               |                  | shipping_template_id                 |               | int                  | 
|               | `gubo`           | user_id                              |               | number or login name | 
|               | `etsy_hook`      | METHODS:                             |               |                      | 
|               |                  | [create_listing, gubo]               |               |                      | 
|  **tumblr**   | `get_info`       | blog_id                              |               |                      | 
|               | `post_blog`      | blog_id                              |               |                      | 
|               |                  | type                                 |               | string               | 
|               |                  | body                                 |               | string               | 
|               |                  | title                                |               | string               | 
|               | `get_following`  | blog_id                              |               | string               | 
|               | `tumblr_hook`    | METHODS:                             |               |                      | 
|               |                  | [get_info, post_blog, get_following] |               |                      | 



Add sizes to arguments based on the API documentation

Add link to API documentation here:

https://www.etsy.com/developers/documentation
 
https://www.tumblr.com/docs/en/api/v2 
