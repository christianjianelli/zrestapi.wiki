The User Switch is an optional feature that is installed with the {z}restapi.
It is basically a custom user authentication mechanism to simplify the development 
of the folowing types of applications: 

* Single Page Applications (SPA)
* Stateless services with token based authentication

### How it works

The ICF service that is the endpoint of the REST API must have a service user configured on its logon data. 
This user must be a service user with no rights to execute anything on the system. The logon process starts with the client application sending the internet user credentials to the server. The credentials are validated and then a user switch is performed. The system switches from the service user to the corresponding dialog user that is set for the internet user that is logging in.

![User Switch](http://www.jianelli.com.br/isinitial/img/auth_process.png)

### Initial Setup

**Create the Business Object ZUSWIU as shown in the figure 1 using the transaction SWO1.**

![Business Object ZUSWIU](http://www.jianelli.com.br/isinitial/img/swo1.png)

Figure 1 - create the business object


**Create the address group ZUSW in the table TSAD7 as shown in the figure 2 using the transaction SM30.**

![Address Group ZUSW](http://www.jianelli.com.br/isinitial/img/sm30_tsad7.png)

Figure 2 - create the address group ZUSW


**Create a new entry in table TSADRV as shown in the figure 3 using the transaction SM30.**

![New entry in table TSADRV](http://www.jianelli.com.br/isinitial/img/sm30_tsadrv.png)

Figure 3 - create a new entry in table TSADRV


### Transactions

* ZTUSW00 - User Switch Setup
* ZTUSW01 - Internet user password maintenance

### Setting up

ZTUSW00 - User Switch Setup

Execute the transaction ZTUSW00.

![Execute the transaction ZTUSW00](http://www.jianelli.com.br/isinitial/img/ZTUSW00_01.JPG)

Create the Internet User and (optionally) setup the user address information.

![Create the Internet User](http://www.jianelli.com.br/isinitial/img/ZTUSW00_02.JPG)

Setup the Dialog Users that will be available for the user switch

![Setup the Dialog Users](http://www.jianelli.com.br/isinitial/img/ZTUSW00_03.JPG)

![Setup the Dialog Users](http://www.jianelli.com.br/isinitial/img/ZTUSW00_04.JPG)

![Setup the password](http://www.jianelli.com.br/isinitial/img/ZTUSW00_04B.JPG)

Setup the User Assignment (Internet User -> Dialog User)

![Setup the User Assignment](http://www.jianelli.com.br/isinitial/img/ZTUSW00_05.JPG)

![Setup the User Assignment](http://www.jianelli.com.br/isinitial/img/ZTUSW00_06.JPG)

 




