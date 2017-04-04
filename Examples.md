* [JSON](#JSON)
* [Multipart Form-Data](#Multipart_Form-Data)
* [URL Encoded](#URL_Encoded)

# JSON

JSON support for Retrolux is provided by the [ReflectionJSONSerializer](ReflectionJSONSerializer) class.

For more information on reflection, refer to [Reflectable](Reflectable).

---

To get a list of items:

```swift
class Person: Reflection {
    var name = ""
    var age = 0
}

let builder = RetroluxBuilder(baseURL: URL(string: "https://my.api.com/")!)
let getUsers = builder.makeRequest(
    method: .get,
    endpoint: "users/",
    args: Void, // Or ()
    response: [Person].self
)
getUsers().enqueue { response in
    if let users = response.body {
        print("Got \(users.count) users!")
    } else {
        print("Failed to get users")
    }
}
```

---

To post an item:

```swift
class Person: Reflection {
    var name = ""
    var age = 0
}

let builder = RetroluxBuilder(baseURL: URL(string: "https://my.api.com/")!)
let createUser = builder.makeRequest(
    method: .post,
    endpoint: "users/",
    args: Person(),
    response: Person.self
)

let newUser = Person()
newUser.name = "Bob"
newUser.age = 3
createUser(newUser).enqueue { response in
    print("User created successfully? \(response.isSuccessful)")
    if let echo = response.body {
        print("Response: \(echo)")
    }
}
```

---

To patch an item:

```swift
class Person: Reflection {
    var id = ""
    var name = ""
    var age = 0
}

let builder = RetroluxBuilder(baseURL: URL(string: "https://my.api.com/")!)
let patchUser = builder.makeRequest(
    method: .patch,
    endpoint: "users/{id}/",
    args: (Person(), Path("id")),
    response: Person.self
)

let existingUser = getExistingUserFromSomewhere()
existingUser.name = "Bob"
existingUser.age = 3
patchUser((newUser, Path(existingUser.id)).enqueue { response in
    print("User updated successfully? \(response.isSuccessful)")
    if let echo = response.body {
        print("Response: \(echo)")
    }
}
```

---

To delete an item:

```swift
let builder = RetroluxBuilder(baseURL: URL(string: "https://my.api.com/")!)
let deleteUser = builder.makeRequest(
    method: .delete,
    endpoint: "users/{id}/",
    args: Path("id"),
    response: Void.self
)

deleteUser().enqueue { response in
    print("User was deleted? \(response.isSuccessful)")
}
```

# Multipart Form-Data

Multipart support is provided via the [MultipartFormDataSerializer](MultipartFormDataSerializer) class.

Multipart data can be sent by sending either [Field](Field) or [Part](Part) objects to the builder.

---

Simple sign-in:

```swift
class LoginResponse: Reflection {
    var token = ""
    var user_id = ""
}

let builder = RetroluxBuilder(baseURL: "https://my.api.com/")!)
let login = builder.makeRequest(
    method: .post,
    endpoint: "login/",
    args: (Field("username"), Field("password")),
    response: LoginResponse.self
)
login((Field("bobby"), Field("abc123")).enqueue { response in
    switch response.interpreted {
    case .success(let login):
        print("Login successful! Token: \(login.token), user: \(login.user_id)")
    case .failure(let error):
        print("Failed to login: \(error)")
    }
}
```

---

Image upload:

```swift
class User: Reflection {
    var id = ""
    var name = ""
    var image_url: URL?
}

let builder = RetroluxBuilder(baseURL: "https://my.api.com/")!)
let uploadImage = builder.makeRequest(
    method: .post,
    endpoint: "media_upload/{user_id}/",
    args: (Path("user_id"), Part(name: "image", filename: "image.png", mimeType: "image/png")),
    response: User.self
)

let image: UIImage = getImageFromCamera()
let imageData = UIImagePNGRepresentation(image)!
uploadImage((Path(someUser.id), Part(imageData)).enqueue { response in
    print("image URL is: \(response.body?.image_url)")
}
```

# URL Encoded

URL encoded bodies are provided by the [URLEncodedSerializer](URLEncodedSerializer) class.

Both [URLEncodedSerializer](URLEncodedSerializer) and [MultipartFormDataSerializer](MultipartFormDataSerializer) use [Field](Field) objects. By default, the multipart serializer will have higher priority. Thus, in order to use URL encoding, you need to manually specify the serializer that you would prefer by adding `type: .urlEncoded` to the `makeRequest` function, like below:

```swift
let login = builder.makeRequest(
    type: .urlEncoded, // This is required else the request will be sent as multipart form-data instead!
    method: .post,
    endpoint: "login/",
    args: (Field("username"), Field("password")),
    response: LoginResponse.self
)
```

---

Basic login example:

```swift
class LoginResponse: Reflection {
    var id = ""
    var token = ""
}

let builder = RetroluxBuilder(baseURL: "https://my.api.com/")!)
let login = builder.makeRequest(
    type: .urlEncoded,
    method: .post,
    endpoint: "login",
    args: (Field("username"), Field("password")),
    response: LoginResponse.self
)
login((Field("bobby"), Field("abc123")).enqueue { response in
    switch response.interpreted {
    case .success(let login):
        print("id: \(login.id), token: \(login.token)")
    case .failure(let error):
        print("Login failed: \(error)")
    }
}
```