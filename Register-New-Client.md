Follow these steps to register a new client in Keycloak. Be sure the correct realm is selected before proceeding.

1. On the left panel under “Configure” select “Clients”. This will open a page which lists all of the clients and allows you to create a new client.
1. Click on “Create” in the top right corner of the table. Give the client an id and select “openid-connect” for the Client Protocol. Then click “Save”.
1. Once the client has been created you will be brought to the client configuration page. To configure this client for the SMART Backend Authorization protocol select the following features:
    1. Enabled: on
    1. Client Protocol: openid-connect
    1. Access Type: confidential
    1. Standard Flow Enabled: off
    1. Direct Access Grants Enabled: off
    1. Service Accounts Enabled: on
    1. Authorization Enabled: on
1. Scroll down and expand the “Advanced Settings” panel. Set the Access Token Lifespan to 5 minutes.
1. Click “Save” on the bottom of the page to apply these changes.
1. The client must now register its public keys. On the same page select the “Credentials” tab from the top menu bar. Set Client Authenticator to “Signed JWT”. The client can register via (a) a URL to get the JWKS (strongly encouraged), or (b) using the JWKS directly. Note the JWKS must have “use” of “sig”.  
Note: In Keycloak 11.0.3+ it appears only JWKS URL works. Using JWKS directly results in a signature error. This has been tested on Keycloak 6.0.1 and works correctly.
    * (a) To register via a URL to get the JWKS set “Use JWKS URL” to “ON” and provide the URL in the “JWKS URL” field.
    * (b) To upload the JWKS set directly ensure “Use JWKS URL” is off. Click on “Import Certificate” and select “JSON Web Key Set” as the Archive Format. Select the file to import and then click “Import”. Once the key has been uploaded the “Public key” and “Kid” fields will be populated.  
1. Click “Save” to apply these changes.


