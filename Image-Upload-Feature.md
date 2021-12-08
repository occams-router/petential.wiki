# User Stories
* When a user signs up for a new account or wants to edit an existing account, they should have the choice of uploading a profile image from their device.
* When a shelter wants to update a pet photo, they should also have the option of uploading an image from their device. 

# Libraries & SDKs
* [Expo Image Picker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
  * `expo-image-picker` provides access to the system's UI for selecting images and videos from the phone's library or taking a photo with the camera.
    * Used `requestMediaLibraryPermissionsAsync` for checking gallery permissions and `launchImageLibraryAsync` for launching the device's image library.
* [Expo Image Manipulator](https://docs.expo.dev/versions/latest/sdk/imagemanipulator/)
  * `expo-image-manipulator` provides an API to modify images stored on the local file system.
    * Used `manipulateAsync` for getting a new URI for a resized image.
* [Cloud Storage for Firebase](https://firebase.google.com/docs/storage/web/start)
  * Cloud Storage for Firebase is built for app developers who need to store and serve user-generated content, such as photos or videos.
    * Used `getStorage` for getting a reference to the storage service.
    * Used `uploadBytes`, `getDownloadURL`, and `ref` for uploading and downloading to the cloud.
* [React Native Paper](https://callstack.github.io/react-native-paper/)
  * Paper is a collection of customizable and production-ready components for React Native, following Google’s Material Design guidelines.
    * Used `TextInput` and `TextInput.Icon` for input field and camera icon pressable button.


# Data Flow
## Uploading an Image to Cloud Storage
1. While on a profile form page, a user clicks on the Paper camera icon on the image input field.
2. Their device requests permission to access their gallery, then launches their image gallery.
3. Once the user selects an image, Expo Image Picker sends back a response to the client containing a URI. 
4. This URI is then used for creating a [blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob).
5. The blob is resized using Expo Image Manipulator.
6. The resized blob is uploaded to Cloud Storage using `uploadBytes`.

## Retrieving an Image and Storing Its URL in Firestore
1. The URI from the uploaded image is used for creating a reference to the image in storage.
2. Then, `getDownloadURL` uses the image ref to retrieve a persistent URL from Cloud Storage.
3. The URL is used to rewrite the imageUrl for this profile's document in Firestore.