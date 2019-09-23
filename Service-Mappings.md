
| Service       | Method           | Args                                 | Size          | Type                 |
| ------------- |:---------------- | :------------------------------------| :------------ | :------------------- |
|  **etsy**     | `create_listing` | quantity                             |   Fixed            | int                  |       
|               |                  | title                                |   Variable            | string               | 
|               |                  | description                          |    Variable           | text                 | 
|               |                  | who_made                             |    Fixed           | enum                 | 
|               |                  | is_supply                            |    Fixed           | boolean              | 
|               |                  | when_made                            |    Fixed           | enum                 | 
|               |                  | shipping_template_id                 |    Fixed           | int                  | 
|               | `gubo`           | user_id                              |    Fixed           | number or login name | 
|  **tumblr**   | `get_info`       | blog_id                              |      Fixed         |                      | 
|               | `post_blog`      | blog_id                              |   Fixed            |                      | 
|               |                  | type                                 |   Fixed            | string               | 
|               |                  | body                                 |   Variable            | string               | 
|               |                  | title                                |   Variable            | string               | 
|               | `get_following`  | blog_id                              |   Fixed            | string               | 


Add sizes to arguments based on the API documentation

Add link to API documentation here:

https://www.etsy.com/developers/documentation
 
https://www.tumblr.com/docs/en/api/v2 
