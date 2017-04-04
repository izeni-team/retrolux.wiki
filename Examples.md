# JSON

JSON support for Retrolux is provided by the [ReflectionJSONSerializer](ReflectionJSONSerializer) serializer.

For more information on reflection, refer to [Reflectable](Reflectable).

---

A basic GET example may look like:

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

A basic POST example may look like:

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

# Multipart

# URL Encoded