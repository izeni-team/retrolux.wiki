# JSON

JSON support for Retrolux is provided by the [ReflectionJSONSerializer](ReflectionJSONSerializer) serializer.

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
    print("User updated successfully? \(response.isSuccessful)")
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

# Multipart

# URL Encoded