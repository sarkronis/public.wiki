# Plugins Getting Started Guide

# Techship Plugin Development Getting Started Guide

## Part One - Steps to be Done Only Once

### Generate GitHub Token

1. Open GitHub.
2. Click on your profile icon.
3. Select **Settings**.
4. Then select **Developer settings** on the left pane.
5. Choose **Personal access tokens**.
6. Choose **Tokens (classic)**.
7. Generate a new token (classic).
8. Choose permissions to **read packages**, optionally choose other permissions if needed.
9. Generate the token and save it to a file.

### Register NuGet Source

Run the following command to register the NuGet source:

```sh
dotnet nuget add source --username [your_github_username] --password [your_token] --store-password-in-clear-text --name techdinamicsgithub https://nuget.pkg.github.com/Techdinamics-Integrations-Inc/index.json
```

### Install Techship Plugin Template

```sh
dotnet new install Techship.CarrierPluginTemplate
```

---

## Part Two - Steps to be Done When Creating a New Plugin

### Create Plugin Folder

Create a folder for your plugin using the format:

```
techship-cp-pluginname
```

Where `pluginname` is the lowercase name of the carrier (e.g., `techship-cp-fedexrest`, `techship-cp-upsrest`, `techship-cp-aramex`, etc.).

### Initialize Git Repository

Open a command prompt in the folder and run:

```sh
git init
```

### Create `src` Subfolder

Create a `src` subfolder inside the plugin repository folder.

### Create a New Solution in Rider

1. Open **Rider**.
2. Choose **File -> New Solution**.
3. In the **Custom Templates** on the left, choose `Techship Carrier Plugin Template`.
4. In the **Solution directory**, set the path to the `src` subfolder:

   ```
   D:\Repos\plugins\techship-cp-pluginname\src
   ```

5. Set the **Solution name** to:

   ```
   Techdinamics.Ship.CarrierPlugin.[PluginName]
   ```

   Where `[PluginName]` is the PascalCase name of the plugin (e.g., `Techdinamics.Ship.CarrierPlugin.FedexRest`, `Techdinamics.Ship.CarrierPlugin.Aramex`, `Techdinamics.Ship.CarrierPlugin.UpsRest`).

6. **Uncheck** "Put solution and project in the same directory".
7. Click **Create**.

### Build and Restore Dependencies

Navigate to the project folder:

```sh
cd Techdinamics.Ship.CarrierPlugin.[PluginName]
```

Run:

```sh
dotnet restore
dotnet build
```

Alternatively, you can do this from the Rider interface.

### Create `tests` Folder

Create a `tests` subfolder near the `src` folder. Place HTTP tests in this folder, similar to tests previously placed in the UnitTest project.

### Request GitHub Repository Creation

Request your team lead to create a GitHub repository for your plugin in channel #techship-development

### Add Remote GitHub Repository

Once the repository is created and you receive the repository URL, run:

```sh
git remote add origin [repo_url]
```

Where `repo_url` looks like:

```
https://github.com/Techdinamics-Integrations-Inc/techship-cp-pluginname.git
```

### Commit and Push

```sh
git add .
git commit -m "Initial commit"
git push -u origin main
```
### Request CI/CD process for uploaded repository

Send formal request to CI/CD specialist to register CI/CD process for your plugin in channel #techship-development

---

## Part Three - Project Structure & Quick Start Guide

Once the project is created, you will have the following structure:

- `MyPluginCarrierService.cs` - Common definitions such as carrier API URLs, service code lists, package type lists, etc.
- `MyPluginCarrierService_Rates.cs` - Rate functions.
- `MyPluginCarrierService_Shipments.cs` - Shipment processing functions.
- `MyPluginCarrierService_Manifest.cs` - Manifesting functions.
- `MyPluginCarrierService_UI.cs` - UI functions.

### Running the Plugin

The plugin builds and runs as a **standalone microservice app** and can be launched from the main app.

### Docker Support

A **Dockerfile** is included in the parent folder, along with:

- `dockerbuild.bat`
- `dockerrun.bat`

These files allow you to build and run the plugin inside a Docker container if needed, although this is typically unnecessary.

### Documentation

An instruction file can be found in `README.md` in the same folder.

---

## Part Four - Registering the Plugin in the Main App

### Local Machine Registration

To register the plugin in the app, insert a record into the `CarrierPlugin` table:

```sql
INSERT INTO TechShip.CarrierPlugin (Id, Url, CreatedOn)
VALUES ('PLUGINCODE', 'http://localhost:50000/', utc_timestamp);
```

Where `http://localhost:50000/` is the URL of the plugin when running locally.

### Dev Server Registration

To register the plugin on the **development server** (URI provided by the CI/CD specialist):

```sql
INSERT INTO TechShip.CarrierPlugin (Id, Url, CreatedOn)
VALUES ('PLUGINCODE', 'http://pluginname.dev.plugins.techship.io/freight/', utc_timestamp);
```

After registering, restart the app.

### CI/CD Integration

Since we use **CI/CD** in our development environment, committing to the **master branch** will automatically trigger the build and deployment of the plugin to the dev server.

---

## Part Five - Tests

### Creating Tests in Rider

Tests must be created using **Rider HTTP Runner** format and placed in the `tests` folder in the repository root.

To attach this folder to the solution:

1. Right-click on the solution in Rider.
2. Choose **Add -> Existing Folder**.
3. Select the `tests` folder.

### Test Design Considerations

Please refer to [Plugin Tests Guideline](Plugin-Tests-Guideline) for detailed testing instructions.

# TechTrack Plugin Development Getting Started Guide

## General

A TechTrack plugin is located at the same repo and project as a TechShip plugin.
It means, changes for tracking API should be made at the same repo and project.

Please make sure that you have made the previous steps for a TechShip plugin before starting development of a TechTrack plugin:
[Part One - Steps to be Done Only Once](Plugins-Getting-Started-Guide#part-one---steps-to-be-done-only-once)
[Part Two - Steps to be Done When Creating a New Plugin](Plugins-Getting-Started-Guide#part-two---steps-to-be-done-when-creating-a-new-plugin)

## Project Structure

- `MyPluginCarrierService_Tracking.cs` - Tracking API implementation, ProcessTrackingBatch().
- `MyPluginCarrierService_UI.cs` - UI functions, BuildTechTrackCredentialsUI().

### ProcessTrackingBatch() Implementation

ProcessTrackingBatch() has ProcessTrackingBatchParameters parameter cointaining Trackings to process and TechShipBillingAccountDto (credentials).
It returns ProcessTrackingBatchResult containing UpdatedTrackings and FailedTrackings.
Your goal here is to implement ProcessTrackingBatch() using ProcessTrackingBatchParameters to fill ProcessTrackingBatchResult.UpdatedTrackings with updated trackings (with events) or/and ProcessTrackingBatchResult.FailedTrackings if some trackings fail.

You should use `MyPluginCarrierService_Tracking.cs` to implement ProcessTrackingBatch(). Besides, all constants and mapping related to Tracking API should be store in this file as well.

Steps to implement:
1. Check if all necessary carrier credentials exist in TechShipBillingAccountDto.
2. Make a request to get events from a carrier API (batch or by one tracking).
3. Check if the response is successful and parsed correctly.
4. Check if events are presented.
5. Map every carrier event to EventDto including: Name, Code, DateTimeLocal, DateTimeUTC, Type, location date, Text, IsMatchedByEventCode. Put updated events to TrackingUpdateDto.NewEvents.
6. Update all necessary tracking fields based on new events: ExpectedInductionDate, InductionDate, DeliveryDate, ExpectedDeliveryDate, TrackingStatus. Put the updated field with values to TrackingUpdateDto.UpdatedFields.
7. Update all necessary custom tracking fields. Put the updated field with values to TrackingUpdateDto.UpdatedCustomFields.
8. If any errors arise, put failed trackings to ProcessTrackingBatchResult.FailedTrackings including an error text and according next monitoring interval. If an error arises for all trackings, put all trackings to ProcessTrackingBatchResult.FailedTrackings with same an error text and according next monitoring interval.

### BuildTechTrackCredentialsUI() Implementation

It's a method to get carrier credentials schema for TechTrack.

Please use the following structure:

```c#
builder.Fieldset("Credentials", f =>
            f.Password(nameof(TechShipBillingAccountDto.AccessKey), nameof(TechShipBillingAccountDto.AccessKey), isRequired: true)
        );
```

## Registering the Plugin

Please refer to [Part Four - Registering the Plugin in the Main App](Plugins-Getting-Started-Guide#part-four---registering-the-plugin-in-the-main-app)

The difference for registering for TechTrack is in the SQL query:

```sql
INSERT INTO TechTrack.CarrierPlugins
(Id, Url, Version, CreatedBy, CreatedOn, ModifyBy, ModifyOn)
VALUES
('PLUGINCODE', 'URL', 1, null, now(), null, null);
```

## Tests

### In Local

For now we don't run TechTrack locally to test a carrier plugin. End-to-end test should be done in DEV.
Locally you should check if ProcessTrackingBatch() and BuildTechTrackCredentialsUI() return the expected result for your test trackings. Locally only the plugin should be run.
Please use your plugin API (2 methods) to verify the result (passing your test tracking number with test credentials to the API).

Feel free to use Rider HTTP Runner tests or Postman. Testing results and payload should be attached.

Requirenments:
1. ProcessTrackingBatch() should return processed trackings without failed ones. Every tracking should have events with all required fields. Also, every tracking should be filled with all required tracking fields.
2. BuildTechTrackCredentialsUI() should return correct structure.

### In DEV

After you deploy and register your plugin in DEV DB, you can test it by TechTrack.

1. Create your carrier in TechTrack: https://v2dev.techtrack.cloud/#/Carriers

2. Configure test carrier credentials for Test Account:
https://v2dev.techtrack.cloud/#/Organizations/Accounts/148/CarrierCredentials
Make sure that you can see the correct credentials structure for your carrier. It's the result of BuildTechTrackCredentialsUI().

3. Create a test tracking in DEV by TechTrack API (under Test Account). You should be able to track this tracking in a carrier sandbox.

Example:
```bash
curl --location 'https://v2dev.techtrack.cloud/api/v2/tracking/create' \
--header 'accept: application/json' \
--header 'x-api-key: a249c88f-d0e3-4caa-bb17-b4a92d8be314' \
--header 'x-user-key: <your-api-key>' \
--header 'Content-Type: application/json-patch+json' \
--data '{
  "originalLocation": {
    "code": "TL1",
    "name": "Test Location 1"
  },
  "trackings": [
    {
      "trackingNumber": "YOURTRACKINGNUMBER",
      "carrierCode": "CARRIERCODE",
      "carrierCredentialsCode": "YOURCREDENTIALSCODE",
      "account": {
        "code": "TESTACC",
        "name": "Test Account"
      }
    }
  ]
}'
```

4. Update your tracking by API

```bash
curl --location 'https://localhost:5001/api/v1/test/update-tracking-with-events' \
--header 'x-api-key: a249c88f-d0e3-4caa-bb17-b4a92d8be314' \
--header 'x-user-key: <your-user-key>' \
--header 'Content-Type: application/json' \
--data '{
    "TrackingId": "YOURTRACKINGNUMBER"
}'
```

5. Check if the response is correct:
- Tracking has all events from a carrier.
- Events have all required fields and types are correct.
- Tracking have all required fields.

Tests results should be attached.