API endpoints

### `POST /login`
* **REQUEST**
    ```json
    {
        "email" : "mail@mail.com",
        "password" : "12345"
    }
    ```

* **RESPONSE** on success
    ```json
    {
        "email": "mail@mail.com",
        "name": "Jan",
        "surname": "Kowalski",
        "picture": "http://localhost:8080/public/img/profiles/default_picture.png"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - User not found or wrong password.
    ```json
    "Wrong email or password"
    ````
    `STATUS_CODE: 404`