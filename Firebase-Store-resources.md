Firestore is a NoSQL database that is hosted by Firebase.
* Works in a system of collections, subcollections, and documents.
* You can read more about it [here](https://firebase.google.com/docs/firestore/manage-data/structure-data)

How to do basic CRUD operations in Firestore:
* Getting the reference to a collection: `const usersCollectionRef = collection(db, "users");`
* Getting the reference to a specific document in a collection (where 'id' is the name of the document): `const usersCollectionRef = collection(db, "users", id);`
* Adding a document to a collection - the second argument is the data in an object: `await addDoc(usersCollectionRef, { name: 'sam' })`
* Updating a document in a collection: `await updateDoc(doc(db, "users", id), { info: updatedInfo })`
* Deleting a document in a collection: `await deleteDoc(doc(db, "users", id)`

//Adding a listener in firebase in order to get real-time updates/have app display the most up to date info
//To have component render updates immediately place a listener in use Effect
//ex 
//This implicit return allows us to unsubscribe
//When you are no longer interested in listening to your data, you must detach your listener so that your event callbacks stop getting called. This allows the client to stop using bandwidth to receive updates.

useEffect(
    () =>
//onSnapshot is listening for any changes to the specific collection we are querying, there can be multiple queries using where and orderBy...
      onSnapshot(
        query(
          collection(db, 'messages'),
          where('petRefId', '==', `${pet.id}`),
          where('adopterRefId', '==', `${adopter.id}`),
          orderBy('timestamp', 'desc')
        ),
//Here we are setting each message in the collection into our messages array in local state, mapping over each doc, spreading the data and adding an id
        (snapshot) =>
          setMessages(
            snapshot.docs.map((doc) => ({
              id: doc.id,
              ...doc.data(),
            }))
          )
      ),
//Don't forget the dependency array as your second argument to prevent your page from re-rendering even if the data has not changed
    []
  );


Many to Many relationships in Firebase: https://medium.com/firebase-tips-tricks/how-to-secure-many-to-many-relationships-in-firestore-d19f972fd4d3

Firebase/Firestore Overview:
https://www.youtube.com/watch?v=v_hR4K4auoQData

Firestore Data Modeling Resources:
A Firestore Data Modeling Session with Jeff Delaney: https://www.youtube.com/watch?v=i-SP9WeZ5SE&t=14s
Firestore Data Modeling - Five Cool Techniques: https://www.youtube.com/watch?v=35RlydUf6xo&t=5s
Model Relational Data in Firestore NoSQL: https://www.youtube.com/watch?v=jm66TSlVtcc&t=3s

Other assorted Firebase Resources:
https://firebase.google.com/docs/firestore/data-model
https://firebase.google.com/docs/database/rest/retrieve-data

"Boilerplate" Options for React Native + Firebase:
https://docs.expo.io/guides/using-firebase/
https://expo.dev/@votepurchase/reactnative-expo-firebase-boilerplate
https://github.com/instamobile/react-native-firebase
Tutorials
https://bartlomiej-klocek.medium.com/how-to-integrate-react-native-firebase-into-expo-d34712eaf64d
https://www.freecodecamp.org/news/react-native-firebase-tutorial/


Multiple Types of Users: 
https://stackoverflow.com/questions/43312896/how-to-separate-two-different-user-in-firebase-android-app
https://stackoverflow.com/questions/46372780/android-firebase-different-types-of-users-login
https://stackoverflow.com/questions/50070240/firebase-authentication-multiple-types-of-users

Linking between the authenticated user and user collection: 
https://stackoverflow.com/questions/40000899/how-to-link-between-authenticated-users-and-database-in-firebase

Seeding in Firebase: 
https://medium.com/@devkarenc/journey-to-the-firebase-seeding-cloud-firestore-and-authentication-4934240438

