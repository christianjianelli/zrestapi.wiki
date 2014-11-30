
# {z}restapi wiki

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

**Step 2 - Implement the Interface READ method**

Go to the Methods tab and implement the method `ZIF_REST_RESOURCE_READ~READ` with the code below.

	METHOD zif_rest_resource_read~read.

	  DATA: ls_response TYPE zst_rest_response_basic.

	  ls_response-success = 'true'.
	  ls_response-msg     = 'Hello World'.
	  ls_response-code    = 200.

	  e_response = ls_response.

	ENDMETHOD.

**Step 3 - Test your service**

Copy the URL below and paste it into your browser's address bar, replace the "host" and "port" with the hostname and port of your server and test your service.

`host:port/sap/zrestapi/myApp/hello_world`

If everything is Ok you will receive the JSON response below.

	{
	    success: "true",
	    code: 200,
	    msg: "Hello World"
	}

