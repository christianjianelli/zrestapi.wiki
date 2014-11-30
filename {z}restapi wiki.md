## Installation

1. **Install SAPLink** - If you already have SAPLink installed in your system you can skip this step. We strongly recommend that you install also the SAPLink plugins. [Click here](https://www.assembla.com/spaces/saplink/wiki/Home)  to view the SAPLink wiki page.

2. **Install zJSON** - If you already have [zJSON](https://github.com/se38/zJSON) installed in your system you can skip this step. Download the latest version of zJSON on GitHub and import the nugg file using the ZSAPLINK program. Don't forget to activate the imported objects respecting the dependencies (dictionary objects first and classes second, in this case).

3. **Install {z}restapi** - Download the latest version of {z}restapi on [GitHub](https://github.com/christianjianelli/zrestapi) and import the nugg file NUGG_ZRESTAPI-x.x.x.nugg using the ZSAPLINK program. Don't forget to activate the imported objects respecting the dependencies (dictionary objects first, interfaces and classes second and finally the reports).

## Usage

The first thing that you have to do is to create a new service in the ICF tree. Go to the SICF transaction and create it under the SAP node like shown in figure 1.

On the Handler list tab inform the class ZCL_REST_HANDLER.

Optionally, for your first tests, you can go to the Logon Data tab and inform Client, User, Language and Password. This way you will not be prompted to inform your credentials.

Save, go back to the previous screen, right click the service and activate it.

![ICF service creation](http://www.isinitial.org/img/ICF.jpg)

Figure 1 - Create the ICF service

![ICF service activation](http://www.isinitial.org/img/ICF2.jpg)

Figure 2 - Activate the ICF service



### Hello World example


**Step 1 - Create the Resource**

Go to transaction SE24 and create a new class:

`ZCL_REST_RESOURCE_HELLO_WORLD`

The text that goes after the `ZCL_REST_RESOURCE_`, in this case `HELLO_WORLD`, defines the **resource name**.

Go to the Interfaces tab and inform the `ZIF_REST_RESOURCE_READ` interface as shown in the figure 3.

![Hello World example step #1](http://www.isinitial.org/img/HelloWorld1.jpg)

Figure 3 - Implementing the interface



**Step 2 - Implement the Interface READ method**

Go to the Methods tab and implement the method `ZIF_REST_RESOURCE_READ~READ` with the code below.

	METHOD zif_rest_resource_read~read.

	  DATA: ls_response TYPE zst_rest_response_basic.

	  ls_response-success = 'true'.
	  ls_response-msg     = 'Hello World'.
	  ls_response-code    = 200.

	  e_response = ls_response.

	ENDMETHOD.

![Hello World example step #2](http://www.isinitial.org/img/HelloWorld2.jpg)

Figure 4 - Implementing the interface method



**Step 3 - Test your service**

Copy the URL below and paste it into your browser's address bar, replace the "host" and "port" with the hostname and port of your server and test your service.

`host:port/sap/zrestapi/myApp/hello_world`

If everything is Ok you will receive the JSON response below.

	{
	    success: "true",
	    code: 200,
	    msg: "Hello World"
	}

![Hello World example step #3](http://www.isinitial.org/img/HelloWorld3.jpg)

Figure 5 - Test your service



### Retrieving parameters

Let's extend our Hello World example to say Hello to everyone!

The form and/or querystring parameters sent in the HTTP request can be retrieved in two ways:

1. They can be retrieved automatically by simply implementing the method GET_REQUEST_TYPE of the corresponding interface. All you have to do is to return the name of the dictionary structure to be used in the automatic value assignment. The values of the parameters are passed to the fields of the structure that have the same name. This assignment is not case-sensitive.

2. Reading the internal table I_T_NVP that contains the Name/Value pairs of all form and querystring parameters of the HTTP request. This internal table is passed as an import pararameter to the CREATE / READ / UPDATE / DELETE methods of the corresponding interfaces.

Let's change our Hello World example to retrieve a "NAME" parameter.

First we have to implement the `GET_REQUEST_TYPE` method to return the dictionary structure name.

	METHOD zif_rest_resource_read~get_request_type.
	    r_request_type = 'ZST_HELLO_REQUEST'.
	ENDMETHOD.

Now let's modify the `READ` method to receive the parameter and use it to compose the return message.

	METHOD zif_rest_resource_read~read.

	  DATA: ls_request  TYPE zst_hello_request,
	        ls_response TYPE zst_rest_response_basic.

	  ls_request = i_request.

	  ls_response-success = 'true'.

	  CONCATENATE 'Hello' ls_request-name
	    INTO ls_response-msg
	    SEPARATED BY space.

	  ls_response-code  = 200.

	  e_response = ls_response.

	ENDMETHOD.

Now let's test our Hello World passing the "NAME" parameter.

`/hello_world?name=Everyone!`

If everything is Ok you will receive the JSON response below.

	{
	    success: "true",
	    code: 200,
	    msg: "Hello Everyone!"
	}
