If you've ever wondered "Can I add a key-value pair to a firebase user object?" well your in luck! Custom claims allows you to add attributes to user accounts for your Firebase app. This allows you to add something like { admin: true} to a user so that when they log into your app you can verify if they are an admin. This is what custom claims are designed to do, which is give different levels of access to different users in your app such as admin, moderator, subscriber, or whatever custom role you need to differentiate levels of access for your users. Custom claims are **NOT** designed to store additional data not related to user access like adding a bunch of extra data for something like a user profile that should be stored in your real-time database. This could cause performance issues when authenticating a user; therefore Custom claims are limited to 1000 bytes in size. Now...how do we do this?

You **DON'T** want to implement the function for adding custom claims on the client side, as this would be a security issue. Normally you can use Firebase functions to do this and run the function pseudo server-side from Firebase. Using Firebase functions does involve upgrading your plan to a paid plan so if you only need to add a few custom claims(read: add admins or other roles) infrequently without the ability to add them from inside the app you can just run a script locally to do so.

The first step is getting your Firebase service account key. Keep it somewhere safe and don't put it in a public repo. You don't want to expose this because this key will allow access to your Firebase. You can only generate this key once so if you lose it you'll have to generate a new one. Go to your Firebase project settings and click on the service accounts tab. When you click on "Generate new private key" it will download a .JSON file.  You will use this in just a bit.

Next, start a **NEW** node.js project is VS Code:
```npm init -y```

Then install the Firebase Admin SDK:
```npm install firebase-admin```

Now create a new .JS file(mine will be named "addClaim.js" in this example) and type the following copying and pasting in the object in your service account key .JSON, your Firebase database URL(same one from your API keys), and the uid of the person you want to add a custom claim to(easiest place to get these are in your Firebase under authentication):
```
const admin = require("firebase-admin")

const fbCred = {(put your service account key object here)}

admin.initializeApp({
  credential: admin.credential.cert(fbCred),
  databaseURL: "(your database URL as listed in your Firebase)"
})

const uid = "(userId you want to add custom claim to)"

return admin
  .auth()
  .setCustomUserClaims(uid, { admin: true })
  .then(() => {
    console.log(`claim added to ${uid}`)
  });
```
As you can see next to the ".setCustomUserClaims" the arguments you're passing to this are the userId you declared above and an object containing the custom claim you want. 

Next, run this in your terminal using node (your file name).js 
```node addClaim.js```

After this you should get the console log message in the above script "claim added to (uid)"

Now that you have added a custom claim you can use it! Hoo-ray!

You can now check if the user has a custom claim set when logging into your app. You can do this by adding a little code in your auth function.

```
const checkLoginStatus = () => {
  firebase.initializeApp(firebaseConfig);
  firebase.auth().onAuthStateChanged(**async** (user) => {
    if (user) {
      **const isAdmin = await user.getIdTokenResult().then((idTokenResult) => idTokenResult.claims.admin)**;
      startApp(**{...user, isAdmin}**);
    } else {
      loginPage();
    }
  });
};
```

You use the "user.getIdTokenResult()" to get your ID token for the user that includes your custom claims. You then can pull your custom claims out of it. You can do this by doing "user.getIdTokenResult().then((idTokenResult) => idTokenResult.claims)". This would give you an object that looks something like this: 
```
{
    "name": "John Doe",
    "picture": "https://lh3.googleusercontent.com/xxxxxxxxx",
    "admin": true, 
    "iss": "https://securetoken.google.com/xxxxxxxxxx",
    "aud": "xxxxxxxxx",
    "auth_time": xxxxxxx,
    "user_id": "xxxxxxxx",
    "sub": "xxxxxxx",
    "iat": xxxxxx,
    "exp": xxxxxxx,
    "email": "xxxxxxx",
    "email_verified": true,
    "firebase": {
        "identities": {
            "google.com": [
                "xxxxxxxx"
            ],
            "email": [
                "xxxxxxxxx"
            ]
        },
        "sign_in_provider": "google.com"
    }
}
```

If they were not an admin because the userId hasn't had that custom claim added to it, it would not have the {admin: true} key-value pair.
In this example I am doing "idTokenResult.claims.admin" which will return the value for the admin key inside the claims object, which it would return true because this person is an admin; however if they were not it would return undefined because the admin key-value pair wouldn't exist.

You can then use the variable you set(in this example "isAdmin") to verify if they are an admin and pass it just like the user to the start app function "(user, isAdmin)". Here I have spread the user object into and object along with "isAdmin" which will just add "isAdmin" as a key-value pair inside the user object when passed to the "startApp()" function(**Shout out Trinity**). This will let you use "user.isAdmin" just like you would "user.uid".

TLDR:
![image](https://user-images.githubusercontent.com/82732748/133909265-6bd9eba0-61d6-4071-804b-79fdbf25a158.png)

