# Postman
## Postman usage
Postman desktop app was used to make calls to the different parts of the API, effort on **'/pet** and **'/pet/{petId}'**, but all the endpoints were tested. Also, postman was used to validate (test) the API endpoint responses.

A collection was created and divided into different folders. The collection can be found in `api-test/postman/` 

![FolderStructure](https://api.ormuco.com:6780/swift/v1/6615e708bc6a4a21911ba2e8117ba6e3/donotdelete/snipets/structure.PNG)

Where each folder is a test set for the endpoints

* pet_ideal: contains test of a "ideal" ordered call to the endpoint, starting with the creation of a pet object, and ending on the deletion of it.
* store: test the store end point in an ideal way
* user: test the user endpoint, also in an ideal way.
* missingValuesCreation: this test creates a Pet object without some fiels (id, status), but the object gets created aniway and a random (or sequential) id is provided.
* updateWrongValues: Modifies the pet object, passing diferent values types to the object (string for number), yet the endpoint accepts this and return a 200 status code.
* listPets: test the list based on the status (available, pending, sold) and also request a list passing a non existen status 'notvalid', the API responds with a empty object, and 200 status code.

For each call there is a small test script, to validate the response status code, and in some cases the presence of strings.

All the test can be executed using the Postman Collection Runer, each set of test or all the collection in one run.

`Note, inside pet_ideal there is a call to thes the image upload, be sure to select a local image before running the call / colection`.