# Exposure Notification Sample Server

The sample server is written to leverage some several Azure services:

## Azure Functions (C#)
The functions project consists of a Web API for submitting temporary exposure keys for new positive diagnoses as well as a time trigger function for creating batch files in blob storage for all users of the client app to download.

### Function Endpoints
 - `PUT /api/manage/diagnosis-uids` -  - Management API to add 'valid' diagnosis unique identifiers (aka `verificationPayload`'s) from the database.  This could be used to integrate other back end systems when new diagnosis results are created an a random identifier is assigned to them.  This function requies an access key.
 - `DELETE /api/manage/diagnosis-uids` - Management API to remove 'valid' diagnosis unique identifiers (aka `verificationPayload`'s) from the database.  Requires a function key to access.
 - `PUT /api/selfdiagnosis` - Invoked by the client when a user submits their temporary exposure keys after confirming a positive diagnosis.
 - `TIMED CreateBatchesTimed` - Timer triggered function which will inspect the database for any unprocessed temporary exposure keys and create a new batch file set with them.


### Configuration

There are several settings to configure in the function.  These can be setup as either App Configuration settings for the function itself, or as Azure Key Vault secrets, or a mix of both.

 - `EN-SkipKeyVault` - Uses only local config files/env vars - set to `true` for debug only!  Default is `false`.
 - `EN-KeyVaultName` - the name of your Azure Key Vault (eg: the `subdomain` from the `https://subdomain.vault.azure.net/` 
 KeyVault url)
 - `EN-BlobStorageConnectionString` - Connection String to your blob storage (NOTE: See the notes in the Blob storage section to ensure you have the appropriate containers configured).  This should be stored as an Azure KeyVault secret.
 - `EN-BlobStorageContainerNamePrefix` - this is the prefix that will be used in the naming of containers in Blob storage for each region your app/server supports.  The default is `region-` which when combined with Canada (`ca`) would result in the container name `region-ca`.
 - `EN-DbConnectionString` - Database connection string.  By default the function is configured to connect to SQL Server.  This can be changed by changing the code in the function.  This should be stored as an Azure KeyVault secret.
 - `EN-DeleteKeysFromDbAfterBatching` - Set to `true` if the keys should be deleted from the database after they are successfully added to batch files.  Setting to false can be helpful for debugging.
 - `EN-DisableDeviceVerification` - Disables Android SafetyNet attestation and iOS DeviceCheck validation on the server.  Set to `true` only for debugging purposes.  The default is `false`.
 - `EN-SigningKey` - Base64 encoded bytes for your Elliptic curve P256 public/private key in PKCS12 (pfx) format.  This should be stored as an Azure KeyVault secret.
 - `EN-SupportedRegions` - Two character ISO 3166 country codes of regions the server supports, separated by semi-colons.

## EF Core 3.1 Compatible Database

The database is used to store incoming temporary exposure keys from positively diagnosed users who have opted to share their diagnosis keys temporary exposure keys to help others.

Any EF Core 3.1 compatible database _should_ work, you will just need to adjust the Startup.cs file of the functions appropriately to configure it.

The database is only used to store new incoming temporary exposure keys from diagnosed users, as well as queryed when the timer triggered function runs (likely 1-2 times / day) to generate batch files.  Most end users of the application will never directly hit a code path which communicates to the database which keeps the database scalability needs and costs much lower.

In this case we are using SQL Server in Azure, and the function code is configured this way by default.

### Database Schema

#### Diagnoses
This table is used to store unique identifiers which will be distributed by the Health Authority of the app to positively diagnosed users alongside their test results.  This code acts as a validation of the diagnosis submission to prevent fraudelent or fake diagnosis submissions.  This code should not contain any personally identifiable information.  The table can be batch populated with random codes which can then be randomly assigned to positive diagnosis results.

**Columns**
 - `DiagnosisUid` (string) - a unique identifier given alonside a positive diagnosis result with unattached from any personally identifiable information
 - `KeyCount` (int) - how many keys have been submitted by the given DiagnosisUid - this can be used to stop spamming if someone acquired a key

#### TemporaryExposureKeys
This table collects the temporary exposure keys of self-reporting positively diagnosed users.  Keys with a TimestampMsSinceEpoch older than 14 days should be deleted from the database.

**Columns**
 - `Processed` (bool) - flagged if it has been included in a batch file
 - `Region` (string) - the region for this key, according to the app
 - `Base64KeyData` (string) - the actual random key data (bytes) in a Base64 encoded string
 - `TimestampMsSinceEpoch` (long) - when the record was created
 - `RollingStartSecondsSinceEpoch` (nt) - temporary exposure key rolling start
 - `RollingDuration` (int) - temporary exposure key rolling duration
 - `TransmissionRiskLevel` (int) - temporary exposure key risk level (1-8)

## Azure Blob Storage
The batch files which are generated by the timer triggered functions are stored in blob storage containers.  The client app looks at the blob storage files to check for new temporary exposure keys and then downloads them to be processed by the app to determine possible exposure risk based on temporary exposure keys the app has observed and stored locally.

Using static batch files stored in Azure Blob storage makes it easy and economical to scale for many many clients.

> NOTE: You must create containers for each region you have configured in your app (via the `EN-SupportedRegions` app setting) with the container name prefix (`EN-BlobStorageContainerNamePrefix` in app settings).  For example, if the supported regions are `za;ca`, and the prefix is `region-` you will need to create the containers: `region-za` and `region-ca`.

## Azure Key Vault

It is highly recommended that you store sensitive data such as Database / Blob storage connection strings and your private signing keys in Azure Key Vault.  The functions are already configured to use Key Vault as a configuration provider, but there is a simple setup required to allow your function app access to the key vault.

In the Azure Portal, navigate to your Function App Service resource.  In the _Settings_ section, navigate to the **Identity** pane.  From here, ensure the status is marked as `On`.  Copy the `Object ID` to your clipboard for the next step.

Next, navigate to your Azure Key Vault resource in the Portal.  In the _Settings_ section, navigate to the **Access policies** pane.  In this section choose `+ Add Access Policy`.  In the `Secret permissions` list, select `Get` and `List`.  Next, _Select principal_ and in the search box, paste the `Object ID` you copied from the previous step.  This should cause your function app identity to show up in the list.  Select it.  Finally, click `Add` to setup the access policy.  Your function should now have access to read KeyVault secrets as application configuration settings.