# wiki-js-w3idSSOsw
w3id SSO on IBM Security Verify Authentication with bluegroup update

## Overview
See the [orginal documentation](docs/originalREADM.md) from the IBM Enterprise Github repository this repository was forked from.

This Wiki.js authentication strategy enables IBM SSO and login updating of Wiki.js bluegroups at login time.

## Prerequisites

1. Access to root userid or sudo root authority on Wiki.js server.
2. Installed a wjsadmins server found at [this](https://github.ibm.com/kurtis/wjs-tools/wadmins) IBM Enterprise Github repository.
3. The following packages need to be installed on the server running Wiki.js.

```
    Node.js version 12.9.1  (Red Hat 7.5 package rh-nodejs12-nodejs)
    npm version 6.14.8      (Red Hat 7.5 package rh-nodejs12-npm)
```

4. The `sbsync` utility found in the IBM Enterprise Github repository [kurtis/wjs-tools](https://github.ibm.com/kurtis/wjs-tools) must be installed on the Wiki.js server. 
5. The `wjsadmin` utility found in the IBM Enterprise Github repository [kurtis/wjs-tools](https://github.ibm.com/kurtis/wjs-tools) must be installed and configured on the Wiki.js server.

## Installation

The installation of this strategy into an existing Wiki.js server is achieved by performing the following steps.

1. Clone this repository locally.
2. Download the following files to the Wiki.js server.
   - `authentication.js`
   - `auth-icon-w3idSSOsw.svg`
   - `definition.yml`
   - `installw3ssog.sh`
3. Log into server running Wiki.js.
4. Obtain sudo root authority or become root user.
5. Stop the current Wiki.js server (the install script checks port 3000).  
6. Switch to the directory where the 3 previous files were downloaded into.
7. Install the strategy code using the following command assuming the Wiki.js installation directory is `/var/wiki`.

```
    # ./installw3ssog.sh /var/wiki
```

## Configuration

1. Setting the following fields in the w3idSSOiw authentication strategry will enable IBM LDAP to be used for userids and passwords.

|Field|Notes|
|---|---|
|Client ID|This value is assigned during the SSO Application Registry process.  See XXX for more information.|
|Client Secret|This value is assigned during the SSO Application Registry process.  See XXX for more information.|
|Discovery URL|This is either the `preprod` (pre-production) or `production` W3id SSO service layer URL.  Select the appropriate server. There will be an error message during the first authentication about a client id not found if the wrong service url is selected.|
|Sync Bluegroups with local group|This slider enables or disables the updating of Wiki.js bluegroups during the login process.|
|Administrators Bluegroup|Leave this field blank.  It is not used during authentication.|
|Bluegroup admin server|This value should be `http://localhost:8080/`.|
|Allow self-registration|This must be enabled.|
|Assign to group|The group must be `Guests`|

2. Scroll down to the bottom of the page and and locate the `Callback URL / Redirect URI` field in the `Configuration Reference` section. 3
3. Copy and save the full URL in this field. 
4. Open the Open [SSO Self-Service Provisioner](https://ies-provisioner.prod.identity-services.intranet.ibm.com/tools/sso/home) page.



5. Click on the `Manage My SSO registrations` tab.

![bdf09639397191a5eb70f24e64910066.png](../../../../_resources/bdf09639397191a5eb70f24e64910066.png)


6. Click the `Edit` link on the w3id application to edit the settings.

![1c074cbfa69084eb5c57d6692da84d0d.png](../../../../_resources/1c074cbfa69084eb5c57d6692da84d0d.png)

7. Click on the `Edit` link on the `Actions` colun in the `Registered SSO Configurations` section on the next page. Note that it will take a few seconds for the next page to appear. 

![ddf51439a2bce5944b8e5b9d648eb136.png](../../../../_resources/ddf51439a2bce5944b8e5b9d648eb136.png)

8. Click on the `Edit` link at the top of the next page.

![95960a6a1ccdd5e90642f86f9e62b157.png](../../../../_resources/95960a6a1ccdd5e90642f86f9e62b157.png)

9. Replace the value in the `Redirect URIs:` field on this page with the saved value `step 3` above. The callback URL will now point back to the correct place for SSO to work correctly.

![36550cf305e109fa207a0f15c9ccb066.png](../../../../_resources/36550cf305e109fa207a0f15c9ccb066.png)

10. Do not change any other fields on this page.
11. Scroll to the bottom of this page and press the `Next` botton.  The next page make take of few seconds to appear.

![21b6f25e08cc6a078006614539bb7f58.png](../../../../_resources/21b6f25e08cc6a078006614539bb7f58.png)

12. Review the callback url at the top of this page and scroll to the bottom of the page and press the `Finish` button.

![922d22728551da85a15420cc4cdc3204.png](../../../../_resources/922d22728551da85a15420cc4cdc3204.png)

13. The `w3id OpenID Connect Client Details` page should appear again.

![7e357aaf79583524afa0a19aedcdc558.png](../../../../_resources/7e357aaf79583524afa0a19aedcdc558.png)

14. Wait for the following two emails to arrive.  The w3id SSO should now be working properly on Wiki.js.

![ecaaba5b1b18b95620ff4285d2f3242d.png](../../../../_resources/ecaaba5b1b18b95620ff4285d2f3242d.png)

![1367a7d58da4cd672b104b83f92aa331.png](../../../../_resources/1367a7d58da4cd672b104b83f92aa331.png)
