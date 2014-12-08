The User Switch is an optional feature that is installed with the {z}restapi.
It is basically a custom user authentication mechanism to simplify the development 
of the folowing types of applications: 

* Single Page Applications (SPA)
* Stateless services with token based authentication

### How it works

The ICF service that is the endpoint of the REST API must have a service user configured on its logon data. 
This user must be a service user with no rights to execute anything on the system. The logon process starts with the client application sending the internet user credentials to the server. The credentials are validated and then a user switch is performed. The system switches from the service user to the corresponding dialog user that is set for the internet user that is logging in.

Check Internet User credentials -> Get the corresponding Dialog User -> Perform the User Switch (Service User -> Dialog User)

### Transactions

* ZTUSW00 - User Switch Setup
* ZTUSW01 - Internet user password maintenance