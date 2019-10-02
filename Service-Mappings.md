
| Service       | Method           | Args                                 | Size          | Type                 |
| ------------- |:---------------- | :------------------------------------| :------------ | :------------------- |
|  **etsy**     | `create_listing` | quantity                             |   Fixed [0,255]           | int                  |       
|               |                  | title                                |   Variable (0,140]           | string               | 
|               |                  | description                          |    Variable (0,inf)          | text                 | 
|               |                  | who_made                             |    Fixed (3)[5,12]          | enum                 | 
|               |                  | is_supply                            |    Fixed           | boolean              | 
|               |                  | when_made                            |    Fixed (17)[5,13]           | enum                 | 
|               |                  | shipping_template_id                 |    Fixed [11]          | int                  | 
|               | `gubo`           | user_id                              |    Fixed   [8]        | number or login name | 
|  **tumblr**   | `get_info`       | blog_id                              |      Variable (0,50]         |                      | 
|               | `post_blog`      | blog_id                              |   Variable (0,50]            |                      | 
|               |                  | type                                 |   Fixed (7)[4,5]            | string               | 
|               |                  | body                                 |   Variable (0,inf)            | string               | 
|               |                  | title                                |   Variable (0,inf)            | string               | 
|               | `get_following`  | blog_id                              |   Variable (0,50]            | string               | 


Add sizes to arguments based on the API documentation

Add link to API documentation here:

https://www.etsy.com/developers/documentation
 
https://www.tumblr.com/docs/en/api/v2 

Variable (x) [y,z] Represents an enum with x number of options, whose minimum length is y and maximum length is z.
