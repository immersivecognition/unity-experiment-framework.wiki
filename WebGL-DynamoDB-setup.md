UXF 2.0 uses the data handler system, which means data can be handled in any number of ways, not just written to a file on your PC. One of these data handlers allows uploading data to an AWS DynamoDB database. This is only supported on the WebGL build target because it uses the AWS Javascript SDK. 

## Outline

The Web AWS DynamoDB data handler can be enabled in the DataHandler tab of the Session component.

<p align="center">
  [[/images/ui-2-0/uxf-datahandler-inspector.png|UXF 2.0 Data Handler]]
</p>

It works like the other data handlers - it automatically handles your data at points when it needs to be written. For example, at the end of the session, UXF takes your trial results, and in this case it will automatically upload them to the DynamoDB. No coding change is needed. UXF automatically creates the tables you need, and constructs the requests on your behalf. You can still manually access the database, too.

## Getting your credentials

First we need to set up our credentials, so that your application can securely write (and perhaps read) from the database. You'll need to use 3 AWS services.

* DynamoDB, the database where data will be stored.
* IAM (Identity and Access Management), which allows you to create permissions to allow reading/writing to the database.
* Cognito, which allows you to create identites (groups of users or applications) with specific IAM permissions. 

Using this method means you do not grant your application unchecked access to all of your AWS services. 

Lets set up the services. We need to set them up all under one region. Use the one closest to you. You can select the region with the dropdown in the top right (I chose `eu-west-2`).

Steps:

* In the AWS console, go to the Cognito service.
    - Click manage Identity Pools.
    - This may take you to automatically create an identity pool. If not, click **Create new identity pool**.
    - Enter a memorable name for the pool, e.g. `UXF Participants`
    - Enable access to unauthenticated identities - this allows uploading of data without users having to sign up.
    - Press create pool.
    - Expand the **View details** foldout, and note the Role Name of the unathenticated identity. Is is probably similar to: `Cognito_UXFParticipantsUnauth_Role`.
    - Press **Allow**.
    - The sample code in the "Get AWS Credentials" box here shows the credentials we will need later.
* In the AWS console, go to Identity and Access Management (IAM).
    - Go to Roles, and **Create Role**. 
    - Select Web identity as the trusted entity and Amazon Cognito as the identity provider.
    - 


