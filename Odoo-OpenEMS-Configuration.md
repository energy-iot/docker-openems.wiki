# Local Docker Setup

Start Postgres, version 15 via docker

`$ docker run -d -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=odoo -e POSTGRES_DB=postgres --name db postgres:15`

Run from directory containing docker-compose.yml file, i.e [.docker-odoo/16.0](https://github.com/energy-iot/docker-odoo/tree/openems/16.0)

`docker-compose up -d`

# Quick overview of Odoo

[Odoo](https://www.odoo.com/) is a comprehensive ERP open source software that allows for easy integration and extension of its core functionality. For the purpose of OpenEMS,  Odoo is used as the Authentication and Authorization manager for OpenEMS edges.  It provides extensive user management features with support for many authentication schemes.  The OpenEMS Odoo plug-in provides the link between Odoo user management and OpenEMS roles. 

# OpenEMS Odoo plug-in
 
This setup applies to the 16.0 directory of[Odoo docker](https://github.com/odoo/docker), forked at [energy-iot](https://github.com/energy-iot/docker-odoo/tree/openems) as well.

[How to Install Odoo on Raspberry Pi](https://community.openems.io/t/how-to-install-odoo-on-a-raspberry-pi/2517 )

# Initial Setup of required Odoo modules

From Odoo portal, Navigate to Apps, In the App search box, type in and Activate the following modules, after clearing any filters, in this order:

1. partner_firstname
1. web_m2x_options
1. openems

 
# Create a new use in Odoo for OpenEMS backend usage

[Guide to Backend Odoo](https://community.openems.io/t/guide-to-backend-odoo/2750 )

Create a new use in Odoo for backend usage. Be sure to set right for OpenEMS usage - at least Read access. Attention: User rights are NOT on the OpenEMS-ribbon! Save setting via the cloud-symbol on the upper left corner.

Now you go to the OpenEMS-App. Go to “Administration” in the upper middle line and create a new setup protocol. There you can choose a Device. It is advised to use names with letters and a trailing number, such as edge0. The trailing number will be used to generate a database entry!
The API-Key you set there will later be used to connect the edge device to backend.
** Upper left corner → Settings → Users and Groups (upper middle)

Go back to Odoo-page in your browser. New devices have to be setup via a new setup protocol.

If there are no errors you´ll find the created ‘‘edge0’’ in device list from Odoo´s OpenEMS-App.

In User settings you can connect an openEMS device to a created user.

Link Odoo OpenEMS Admin User to OpenEMS edges

From Settings, navigate to Users & Companies, Users

Double click on the OpenEMS user you want to configure

Under Access Rights Tab, Go to OTHER, OpenEMS,  Select “Manager” from drop down

Under OpenEMS Tab, Set Global Role to Admin

Under OpenEMS Tab, Add Role raws for each edge

Get Odoo generated API-Key for edges to configure in OpenEMS Backend

In Odoo, Navigate to OpenEMS App, OpenEMS Edge, Devices

Click on each device listed, Select Security Tab to see the generated API-Key and Installation Key:


Note the  API-Key that should be populated with a unique key that can later be referenced from the OpenEMS Edge Apache Felix Configuration where you activate a Controller Api Backend entry for communication with the Backend.

`E3SZ5xdJ2FJ0jPMtajdm`

`Q5XT-T92C-B8JZ-MMOG`

# Link to OpenEMS via Apache Felix

Now, go to your OpenEMS Backend Apache Felix configuration manager:

[http://localhost:/system/console/configMgr](http://localhost:8079/system/console/configMgr)

Set and save the Metadata.Odoo configuration using the credentials used at the beginning of this process

 

 

Delete or disable any other Metadata configs

# Use Odoo Users to Login to OpenEMS UI

Next, open your OpenEMS UI, which is running on your Backend server, and log in using one of the user credentials you created in Odoo.



# Steps to setup on AWS