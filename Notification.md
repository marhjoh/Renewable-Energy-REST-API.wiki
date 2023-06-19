To get notified by a given amount of calls a country has, register a webhook with this service.
Note that firebase must be setup! [Read this section!](#firebase-setup-not-optional)
To the body make sure to add: <br>
    - the url that should be invoked<br>
    - the alpha code of the country that you want to be notified by<br>
    - the number of calls to be notified if the event is for calls. <br>
    - the type of event to be notified on. See [the notification types here.](#notification-event-types)
<br>

### Setting up a new notification subscription: <br>
Provide the following details to get notifications to the given url. The standard way is that the user will receive a GET request for the given url in the body. Here is how you register a notification: 

```
    REQUEST: Post
    PATH: "/energy/v1/notification" 
    BODY: 
    {
        "url": "The given url for the webhook to call",
        "country": "Alpha code of the country",
        "calls": "Number of calls for notification"
        "event": "Type of event"
    }
```

The response should be **201 Created** if all went well. See the error message for more details. <br> 
You should also the webhook ID in the body of the response. This ID is important, so save it for either deletion or retrieving details about it. Here is an example response: <br>

```json
    {
        "webhook_id": "OIdksUDwveiwe"
    }
```

### Deleting a notification subscription: <br>
To delete a webhook, send a DELETE request to the following endpoint, including the ID of the webhook in the URL:

```
REQUEST: DELETE
PATH: /energy/v1/notifications/{webhook_id}
```
<br>
Look at the status code for how the request for deletion went. If the status was: <br>
-  400: Please make sure that you added an ID the url. <br>
-  200: Webhook was either found and deleted, or not found (so nothing happened) <br>
-  500: Internal error while trying to delete the webhook. See the status endpoint to check if all services are running
<br><br>

### Retrieving information about a notification subscription: <br>

To get only information for a single given notification, use the id in the request: 

```
REQUEST: GET
PATH: /energy/v1/notifications/{webhook_id}
```

Look at the status code and message if no webhook was received. <br>
If there is a webhook with the given ID, the response could look like this:

```json
{
    "webhook_id": "ID_of_the_webhook",
    "url": "Url_of_the_registration",
    "country": "Alpha_code_of_the_country",
    "calls": "The_amount_of_calls_that_needs_to_be_for_invoking",
    "event" : "The event type of the notification",
    "created_timestamp": "Server_timestamp_when_the_webhook_was_created",
    "invocations": "The_amount_of_times_the_country_with_the_given_alpha_code_has_been_invoked"
}
```

### Retrieving information about all notification subscriptions <br>

To get all the notifications that are stored in the register: 

```
REQUEST: GET
PATH: /energy/v1/notifications/
```

Should return a list of all webhooks. Could also be empty if non are registered yet. Expected response would look like this; <br>

```json
[
    {
        "webhook_id": "ID_of_the_webhook",
        "url": "Url_of_the_registration",
        "country": "Alpha_code_of_the_country",
        "calls": "The_amount_of_calls_that_needs_to_be_for_invoking",
        "event": "The_type_of_event",
        "created_timestamp": "Server_timestamp_when_the_webhook_was_created",
        "invocations": "The_amount_of_times_the_country_with_the_given_alpha_code_has_been_invoked"
    },
    ...
]
```

### Notification Event Types

This service offers three types of of events:

- **PURGE:** 
  - **Description:** Notification if the service had to purge webhooks (due to stepping over the limit)
  - **Does it delete itself after invocation?** No, the notification is saved.
  - **Example of registration:**
      ```
      REQUEST: Post
      PATH: "/energy/v1/notification" 
      BODY: 
      {
        "url": "https://webhook.site/url-stuff",
        "event": "purge"
      }
    ```
- **CALLS:**  
  - **Description:** When the number of invocations is dividable by the calls number
  - **Does it delete itself after invocation?** No, the notification is saved.
  - **Example of registration:**
      ```
      REQUEST: Post
      PATH: "/energy/v1/notification" 
      BODY: 
      {
        "url": "https://webhook.site/url-stuff",
        "country": "NOR",
        "calls": 4,
        "event": "calls"
      }
    ```
- **COUNTRY_DOWN:** 
  - **Description:** If the country API goes down, a notification is sent. Only happens if the status endpoint gives other status code for the country API then **200**
  - **Does it delete itself after invocation?** Yes, once invoked, a new notification is needed.
  - **Example of registration:**
      ```
      REQUEST: Post
      PATH: "/energy/v1/notification" 
      BODY: 
      {
          "url": "https://webhook.site/url-stuff",
          "event": "country_down"
      }
      ```

Here is an example of the JSON response you will receive when a notification is triggered based on the calls event:

```json
    {
      "webhook_id": "32b184e5bc9e9bee7fdff1362dc2e05bc7174290a4cc3622cd39f5b1803c97e6",
      "url": "https://webhook.site/sample_url",
      "country": "NOR",
      "calls": 2,
      "event": "CALLS",
      "invocations": 38,
      "message": "Notification triggered: 38 invocations made to NOR endpoint."
    }
```    

### Purging mechanism

When the user adds a notification, a method called PurgeWebhooks is called. It checks if the amount of webhooks is now over the limit. If it is, then it starts removing the oldest notifications. It only removes enough webhooks so that the total amount of notifications are stored is under the limit. By default, the total amount of webhooks allowed is **40**. This could also be changed in the `constants` file. 

- Did not choose to delete webhooks that has the least amount of invocations, because new notifications would be deleted. 
- Improvements could be to update the creation time, whenever information has changed. Disregarded this due to conflict of naming: creation does not imply last updated, and also another field to keep track on would lead to unnecessary storage of data.

## When is invocations incremented?

Whenever there is a request to the third party api, `restcounties`, we increment all the webhooks for that country with one. In the same function we notify the user, if the condition of being notified is met.  

## Firebase setup (NOT OPTIONAL)

Using the firebase cloud storage called: [Firestore](https://firebase.google.com/docs/firestore). The application uses firestore to store webhooks in form of documents. See document databases for more information on how this works. The technical aspects for getting this to work is; <br>

> 1) Having a firestore credentials file in the root folder of the project. <br>
> 2) The credentials file MUST be called **cloud-assignment-2.json**
> 3) Manually created two collections called: **test_collection** and **webhooks**

<br>
<b>Note:</b> changes might lead to errors, so don't. <br>
This is also located in the constant code: <br>

```go
const (
	....
	FIRESTORE_COLLECTION = "webhooks" 
	FIRESTORE_COLLECTION_TEST = "test_collection" 
	FIREBASE_CREDENTIALS_FILE = "cloud-assignment-2.json" 
    ...
)

```