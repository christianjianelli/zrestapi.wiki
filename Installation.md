1. **Install SAPLink** - If you already have SAPLink installed in your system you can skip this step. We strongly recommend that you install also the SAPLink plugins. [Click here](https://www.assembla.com/spaces/saplink/wiki/Home)  to view the SAPLink wiki page.

2. **Install zJSON** - If you already have [zJSON](https://github.com/se38/zJSON) installed in your system you can skip this step. Download the latest version of zJSON on GitHub and import the nugg file using the ZSAPLINK program. Don't forget to activate the imported objects respecting the dependencies (dictionary objects first and classes second, in this case).

3. **Install {z}restapi** - Download the latest version of {z}restapi on [GitHub](https://github.com/christianjianelli/zrestapi) and import the nugg file NUGG_ZRESTAPI-x.x.x.nugg using the ZSAPLINK program. Don't forget to activate the imported objects respecting the dependencies (dictionary objects first, interfaces and classes second and finally the reports).

### Troubleshooting

If you are installing the {z}restapi in a SAP WebAS system that doesn't have the Business Suite installed you may have one of (or all) the following errors during the activation:

* Activation of the class ZCL_USW - LFA1 doesn't exist. Solution: delete the GET_VENDOR method.
* Activation of the table ZTBUSWPR - Data Element ERZET doesn't exist. Solution: change it to UZEIT.
* Activation of the table ZTBUSWPR - Data Element LOEKZ doesn't exist. Solution: change it to CHAR1.

