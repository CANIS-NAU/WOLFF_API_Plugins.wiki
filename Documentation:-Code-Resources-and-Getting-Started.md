# Introduction 
This page introduces the code documentation for the proxy software written for the WOLFF project. Details for getting started with the codebase are included along with a description of the database for the Etsy application. The software and logical dependencies are also described. After reading this article, the reader should be ready to start using the existing software to set up a client and proxy server. While discussion is focused on the Etsy service, readers will gain insight into some of the considerations that must be made when extending the proxy to support another application. 

# Software Requirements 
All software was developed on a Linux machine running Linux Mint. Limited testing has been performed on MacOS, so some details may differ slightly.
The proxy server has a few key dependencies: 
- [python3.6](https://www.python.org/downloads/) or later 
- [paho-mqtt](https://pypi.org/project/paho-mqtt/#installation)
- [requests-oauthlib](https://pypi.org/project/requests-oauthlib/)
- [mosquitto](https://mosquitto.org/) or another MQTT broker.
- [sqlite3](https://docs.python.org/3/library/sqlite3.html)<sup>1</sup>


1: The SQLite3 DBMS must also be installed on the user's machine. This process may be different for each user and operating system. 

# Initial Setup 
Once all of the software dependencies have been met, a few logical dependencies must be met to ensure the proxy software is able to work correctly. Some parts of the proxy use an on-disk directory structure to track information about a client. 

Before describing the structure of this on-disk directory in great detail, we first observe the structure as output by ```tree```:
```
clients
└── client_1
    └── etsy
        ├── oauth1
        │   └── keys.tsv
        └── shipping_template_id
            └── shipping_template_id.txt
```

The top-level ```clients``` directory should be located in the ```WOLFF_API_PLUGINS``` folder that is created when the repository is cloned. Within the ```clients``` directory, each client (user of the proxy server) is given its own folder. The ```client_x``` nomenclature, where 'x' is an integer that uniquely identifies the client, must be used.

Each application the client uses will be given its own directory within the client's directory. In the example, etsy is shown. Within the application-specific folder we find data that is necessary to: (_i_) make requests on behalf of the user (```oauth1/keys.tsv```); and (_ii_) identify the client that is making the request given the encoded message that was sent to the proxy (```shipping_template_id/shipping_template_id.txt```). The structure of the oauth1 file is described in a following section (Authentication). The structure of the shipping_template_id is described below.

When configuring their shop, an Etsy shop owner creates shipping templates that describe the cost of shipping the product to the purchaser, the originating location of the item, etc. Each of these templates has a unique ID. When creating a listing via the Etsy API, a shipping template ID must be included. Because there is no room in the 13-byte ```create_listing``` payload to provide a user id, this shipping template ID is used instead. In the ```shipping_template_id.txt``` file, the shipping template IDs for a user are included, one per line. Since each ID is unique, we can identify the client making the request from the shipping template ID that was included in the original request, which enables the proxy to get other information about the client, such as their authentication credentials. 

Each supported application will have a different way to identify a client from an encoded message similar to the shipping template ID example. The file structure that supports the application-specific identification scheme will be configured in the software for each service. 

## Authentication
Recall the structure of the directory the proxy uses to manage certain client information from the previous section. 
the file ```clients/client_1/etsy/oauth1/keys.tsv``` stores _client_1_'s OAuth1 keys for the Etsy REST API. The file is formatted in the following tab-delimited manner: 

```
client_key	XXXX
client_secret	XXX
resource_owner_key	XXXXX
resource_owner_secret	XXX
```

This information can be thought of as two tuples ( ```client_key```, ```client_secret``` ), and ( ```resource_owner_key```, ```resource_owner_secret```). 
The client key and client secret are used by the Etsy servers to recognize the user application registered with their API that is making the request. The resource owner key and resource owner secret are used to identify the user the application is making the request on behalf of. Without the resource owner key and resource owner secret a very limited set of functions can be utilized. 
An interactive script to generate the credentials for Etsy can be found [here](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/scripts/get_etsy_keys.py).


## Database 
Some of the steps in the Etsy application use an on-disk database that stores pertinent information for different steps. The database is used in the following ways:
- To store the listing IDs that are generated by Etsy after a user posts a listing. Because this listing ID is generated by Etsy, we are not certain of the rules it follows. Consequently, we use a database-generated primary key to associate with this listing ID. This primary key is referred to as the RecordID in the database -- all references to this RecordID are to this same primary key. 

- To store the quantity of an item that was created by the user in ```create_listing```. This quantity is created when the user first posts a listing. When the user calls ```check_product_purchase```, the proxy server queries the Etsy servers for the quantity of this item. The proxy server then compares the quantity returned by the Etsy servers to the quantity that is stored in the database. The quantity is then updated in the database, and the difference (the number of items that have been sold) is returned to the user. 

- To associate client Etsy Listing IDs with the client (as identified by the proxy server) that posted the listing.

### Database Creation  
To achieve the above operations of the database, three tables have been created. These tables are relatively simple: each contains a primary key and a single value. To create a blank database for Etsy, execute [```create_db.py```](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/scripts/create_db.py). This script will create all of the necessary tables for the Etsy service. To populate the database, use the [```simple_etsy_client.py```](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/simple_etsy_client.py).  Currently, the database is expected to be named ```wolff_db.db```.

# Documentation

## Database Schema
The schema of the database is shown in [this document](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/doc/database_schema.pdf). A brief description of each of the tables follows:

**ApplicationRecord**
This table has two rows: _RecordID_ and _ListingValue_. 
- **RecordID**: This is the primary key that is generated by the DBMS. When the listing is first created, this value is returned to the client. Any other requests made by the client for this listing will include this value. 
- **ListingValue**: This is the actual ID of the listing that was generated by Etsy. Any message to the Etsy API servers about this listing will contain this ListingValue as one of the parameters. 

**AppUser**
The AppUser table associates the EtsyListingID of a listing with the client identifier, e.g. ```client_1```, that posted the listing.
This table has two rows: _EtsyListngID_ and _ClientID_:
- **EtsyListingID**: The ID of the listing that was returned by Etsy when the listing was first created.
- **ClientID**: the ID of the client that created the listing; an example value is ```client_1```. This ID is the name of the directory found in the ```clients``` folder described previously.

**EtsyListingStock**
The EtsyListingStock table is used to keep track of the number of items that are currently in stock for a listing that was created by the user. This table has two rows: _RecordID_ and _QuantityInStock_:
- **RecordID**: The ID of the listing that was generated by the database when the listing was first created.
- **QuantityInStock**: The number of items that are currently in stock for this listing, according to the database. If ```check_product_purchase``` has not been called since the last purchase of an item, this value will be out of date. 

In future iterations, it is probably best to move away from the file system structure described in the "Authentication" section and use a database instead. 

## Detailed Code Documentation 
For detailed documentation of the code, please refer to [this document](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/doc/latex/refman.pdf), where the details of each class and member method are included. For an illustrative example of the logic flow of the program when interacting with the Etsy servers, please refer to [this article](https://github.com/CANIS-NAU/WOLFF_API_Plugins/wiki/Documentation:-API-Details-and-Implementing-a-New-Service).
# Minimum Working Example 
Once the above has been completed, you should be ready to use the client and proxy server software. In this example, we focus on the ```create_listing``` method of the Etsy API. To begin, ensure that you are in the ```WOLFF_API_Plugins``` directory that is created when the repository is cloned. To post a listing to Etsy, 3 scripts are involved: 
- [simple_etsy_client.py](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/simple_etsy_client.py) -- The script that emulates the end-user-device that will make the request.
- [node_proxy.py](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/node_proxy.py) -- The script that simulates the LoRa portion of the end-to-end pathway.
- [mqtt_server_main.py](https://github.com/CANIS-NAU/WOLFF_API_Plugins/blob/master/mqtt_server_main.py) -- The proxy that will perform the request on behalf of the user.

To begin, ensure the MQTT broker is running on your machine. If you installed Mosquitto earlier and it is running, running the command:
```
ps -aux | grep mosquitto
```
will yield a result similar to:
```
mosquit+   959  0.0  0.0  48024  5744 ?        S    09:18   0:10 /usr/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf
```

A similar process may be performed for other MQTT brokers. Once you have ensured that the MQTT broker is running, start the proxy server and node proxy with the following commands:
```
./mqtt_server_main.py --ip 0.0.0.0 --port 1883 --update_port 5555 --db_file wolff_db.db
```
```
./node_proxy.py --client_ip 127.0.0.1 --client_port 5556 --broker_ip 127.0.0.1 --broker_port 1883
```

Then, you may run the client script:
```
./simple_etsy_client.py --ip 127.0.0.1 --port 5556
```

For detailed information regarding each script's usage, we refer you to the help information generated by the script when you pass the ```-h``` or ```--help``` flags to the script itself.
If successful, a listing will have been posted to you Etsy shop, and its record has been recorded to the database file on the proxy server. 