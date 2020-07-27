# Introduction 
In this article, we provide a detailed walk through of the code executed in two different Etsy services: (_i_) creating a new listing, and (_ii_) updating the listing that is created in (_i_). We assume the reader has successfully set up the software described in the [previous article TOOD: LINK]().
Remember to say that some of the code has been removed, such as logging. 
# Creating a Listing

What steps are involved? 
Start at simple_etsy_client.
- What does the client do once the user runs the script? 
- What steps does the code go through? 
- Encoding the message, etc?

Here are some of the imports that are shown:

```python
#!/usr/bin/env python3
import wolff_api_plugins.client.api_hook as hook
import wolff_api_plugins.client.client as client
import wolff_api_plugins.client.server_connection as conn
import wolff_api_plugins.client.message as message
import json
import sys
import time
import logging
import argparse
```

## Creating the APIHook: Creating a Method For The Application 
```python
    args = { 'quantity': 0, 'title': '', 'description': '',
                'price': 0, 'who_made': '', 'is_supply': True, 'when_made': '',
                'shipping_template_id': 0
           }

    create_listing = hook.APIMethod( uri = 'listings',
                                     args = args,
                                     http_method = 'post',
                                     name = 'create_listing'
                                   )

```
### Args Dictionary: What's required? 

### The APIMethod Class
Each method in an API will have a different URI to make the call to, a different set of arguments, a different HTTP method, etc. Because of the complexities involved in modeling different API methods, the APIMethod class, located at [api_hook.py](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/wolff_api_plugins/client/api_hook.py), has been created. The constructor for this class shown above takes the arguments that are listed. Each of them is described in detail below:
- URI:
- args: 
- http_method:
- name

A description of the above: Taking a step into the APIMethod code to take a look at what is happening and what's required. 
Does the type of the arguemtns in the dictionary matter?

```python
    connect = conn.TCPServerConnection( ip = cli_args.ip,
                                         port = cli_args.port
                                      )
```
### The ServerConnection Class TODO: Add link to the class 
Because of the different backbone technologies that can be used by the client, the type of connection that a client uses has been parameterized. Here, we have teh TCPServerConnection, which takes the IP address and port to send data over the internet to. Other server connections can be supported as well, but this is the one that is used here to connect to either the proxy or to the ESP-32 device that is running the client code. 


```python 
    etsy_hook = hook.APIHook( service = 'etsy',
                              methods = [ create_listing ]
                            )

```

### What is an APIHook? 
The APIHook class, located in (api_hook.py)[] is a collection of APIMethods (explained above) that make up a 'service'. A service is a collection of APIMethods. This APIHook is used by the client software, allowing the Client class to use a bunch of different services and each of the methods within that service. Each client is created for a single service, so we can have an Etsy Client (like the one in this file) which supports a bunch of different methods, each created as we have shown above; additionally, we could have a Tumblr Client that will perform the above steps in a similar manner. 

Hook? What is this? What is a service, what are the methods?

```python 
    etsy_client = client.Client( connection = connect, endpoint = etsy_hook,
                                 message_type = message.EtsyMessage
                                )
    etsy_client.specialize()

```
### Creating the client
The client class ( ()[] ) is a class that represents the client itself -- the class has. A unique client is a triple: ( connection, endpoint, and service). Each client also represents the user of the client, specified with the ```client_id``` argument to the constructor. You can have different types of client, even within the same service. The client will send any messages over the connection that is specified, and uses the APIHook that is included to generate the messages that it sends. So a client is truly an Etsy client for example, the client goes through a process called specialization. 

### Specializing the client 
Instead of interacting with a client by interacting with its APIHook, the client class undergoes a process called "specialization". This process is invoked by the ```specialize``` method of the ```Client``` class. This method looks like this:
```python
     def specialize( self ):
        for method in self._endpoint.get_methods():
            logging.getLogger().debug( f"Specializing client with method: {method.get_name()}" )
            self._specialize_with( self._endpoint, method )
```
The endpoint is the APIHook that was created earlier. 

And then specialize_with is: 
```python

 def _specialize_with( self, endpoint, method ):

        """
        A prototype for the new method to add 
        to our client. The actual method that is defined will 
        already have uri and http_method defined by the method 
        passed to this function.
        
        """
        def new_method( self,
                        service = "",
                        http_method = "",
                        **kwargs
                      ):
            m_args = dict()

            http_method.set_args( kwargs )

            m_args[ 'service' ] = service

            # credentials may not be included, especially in the
            # 'smart-server' setting
            try:
                m_args[ 'credentials' ] = self.get_credentials().as_dict()
            except AttributeError:
                pass

            m_args[ 'method' ] = dict()
            m_args[ 'method' ][ 'params' ] = http_method.args_as_dict()
            m_args[ 'method' ][ 'name' ] = http_method.get_name()
            m_args[ 'method' ][ 'http_method' ] = http_method.get_http_method()
            m_args[ 'client_id' ] = self.get_id()

            ret = self.get_connection() \
                      .send( self.get_message_type()( m_args ) )

            http_method.clear_args()

            return ret

        service = endpoint.get_service()
        http_method = method.get_http_method()
        args = method.args_as_dict()

        method_name = method.get_name()

        fn = lambda **kwargs: new_method( self, service = service,
                                          http_method = method,
                                          **kwargs
                                        )
        
        setattr( self, method_name, fn )
```

#### Fine-grained specialization of the client

The specialize method merely calls specialize_with in a loop, but what does specialize_with do? We note that (endpoint, method) in the parameters are the endpoint (Such as Etsy) and the method that is a part of the endpoint that is being modeled by the client. This method works by creating a new function that represents the method of the endpoint, and actually adding that method as a member of the class itself. This way, you can call client.method instead of client.get_endpoint.method, which makes it truly a client of type x. We break it down as follows: 

```python
        def new_method( self,
                        service = "",
                        http_method = "",
                        **kwargs
                      ):
            m_args = dict()

            http_method.set_args( kwargs )
```
All of the methods a client is specialized with will have the same basic set of arguments:
- service
- http_method I think this is something else? I'm not sure 
- kwargs 

The kwargs argument will be unique to each of the methods taht is supported, and this is the dictionary that is passed into the original argument of the APIHook method (remember that from earlier?). 
The new method is the string name name of the method, such as ```create_listing``` for the create listing API method. 

**Setting up the args for the new method**. Once we fart 

```python
            m_args[ 'method' ] = dict()
            m_args[ 'method' ][ 'params' ] = http_method.args_as_dict()
            m_args[ 'method' ][ 'name' ] = http_method.get_name()
            m_args[ 'method' ][ 'http_method' ] = http_method.get_http_method()
            m_args[ 'client_id' ] = self.get_id()
```

Go into some of the details about specialization, talk about why it's only done to make supporting services using Python easier. 
```python
    # save args to a dict so we can write to a file to update later
    request_args = { 'quantity': 2, 'title': "title_1",
                     'description': "desc_1",
                     'price': 1.11, 'who_made': 'i_did', 'is_supply': True,
                     'when_made': 'made_to_order', 'shipping_template_id': 84634415230
    }
    resp = etsy_client.create_listing( **request_args )
```
Go into lots of detail after this point, walking through what happens with encoding, etc. 

```python 
    resp_decoded = int.from_bytes( resp[ 2 : 6 ], 'big' )
```
 
This is a more simple one, just talk about the structure of the encoded response. 
# Updating a Listing 