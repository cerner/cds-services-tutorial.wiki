Now that we know how to setup CDS Services in the discovery endpoint, and have seen how to add `POST` routes to our own CDS
Services, you can try a few different exercises to either edit or add CDS Services.

Note: While your localhost server is still running, any changes made to the Express app will update the server automatically,
so you don't need to restart the server every time you want to update the Express application.

## Exercise - Playing with CORS

We’ll start with a few introductory steps to observe the effects of changing CORS configuration, review the endpoints we have so far, and touch on browser console debugging.

Use your browser’s JavaScript console to view the calls being made from the public sandbox. (E.g. info for [Chrome](https://developers.google.com/web/tools/chrome-devtools/javascript/) or [Firefox](https://developer.mozilla.org/en-US/docs/Tools/Web_Console/Opening_the_Web_Console))

### Step 1 - Allowed Methods

1. Turn off access to `GET` as an allowed method
   * Refresh the sandbox to rediscover your endpoints.  What happens?  What’s in the browser console?
   * Can you still access the discovery endpoint using `curl` or `Postman`?

2. Restore access to `GET` and turn off access to `POST`
   * Refresh the sandbox to rediscover your endpoints
   * What happens when you load the Patient View tab?  What’s in the console?

3. Clean things up by restoring access to the original three http methods.

### Step 2 - Allowed Origins

Update the CORS configuration to limit browser calls to the public sandbox origin and verify successful discovery and hook invocation.  Refer back to the resources listed on [[Cross Origin Resource Sharing (CORS)]] if you need to confirm syntax.

## Exercise - Customizing a Card with Prefetch Data

Include the birth date in the `patient-view-example` CDS Service response in the `detail` attribute of the `card`. See it render on the 
CDS Hooks Sandbox.

Hint: See how the `detail` attribute is included in a card [here](http://cds-hooks.org/specification/1.0/#cds-service-response)

## Exercise - Returning an App Link Card

Add a SMART app link to the response of either CDS Service we have already created. You can add your own SMART app launch URL if you have one,
or you can use this launch URL for the Cerner [SMART on FHIR Tutorial App](https://github.com/cerner/smart-on-fhir-tutorial):

> [http://engineering.cerner.com/smart-on-fhir-tutorial/example-smart-app/launch.html](http://engineering.cerner.com/smart-on-fhir-tutorial/example-smart-app/launch.html)

See the [CDS Service Response](http://cds-hooks.org/specification/1.0/#cds-service-response) section of the CDS Hooks documentation for a refresher on how to add links to cards.

Once you have modified the service response to include the SMART app links, try launching it in the sandbox.

## Exercise - Create a New Service that Queries for Needed Data

**Goal:** Create another CDS Service in `index.js` for the `patient-view` hook that only returns a card with a `warning` indicator if the patient has a condition of
hypertension with the specific SNOMED code, `1201005`. The `summary` property of the card should display the specific condition the patient has.

To test this functionality, you can use the default patient for the sandbox.

### Step 1 - Return Card for All Patients

To start, create a new service that returns a warning card for hypertension for any patient in context of the request.  This allows you to ensure that the service is 1) discoverable and 2) establish your card design.

### Step 2 - Construct FHIR Query

Capture the FHIR endpoint and default patient provided in the request and use a tool like `curl` or `Postman` to construct a working FHIR query to discover whether that patient has the SNOMED code mentioned above.

Hint: Use the `Condition` FHIR resource to grab conditions of the patient. Make sure to check that the `system` property in the `code` part of the Condition resource has the value of `http://snomed.info/sct`.

### Step 3 - Return Card for Only Patients With Hypertension

Use a library (e.g. [axios](https://github.com/axios/axios)) to identify whether the patient in context has hypertension and only return the card if this holds true.

For testing, you can query for another patient without hypertension to verify that your logic discovers the condition successfully.



Next step: [Next Steps](Next-Steps)