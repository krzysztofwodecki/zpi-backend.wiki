Tutaj dokumentujemy przygotowane endpointy API.

### `GET /test`

* RESPONSE
    ```json
    "Dziaa"
    ```
    `STATUS_CODE: 200`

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

### `POST /sendCode`
* **REQUEST**
    ```json
    {
        "email" : "ankiette22@gmail.com"
    }
    ```

* **RESPONSE** on success - email sent to user.
    ```json
    "Email sent."
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - no user with such email.
    ```json
    "Wrong email."
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - empty JSON, no JSON body sent or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - server-side email failure.
    ```json
    "Email could not be send."
    ````
    `STATUS_CODE: 500`

### `POST /recoverAccount`
* **REQUEST**
    ```json
    {
        "recoveryCode" : "54568501"
    }
    ```

* **RESPONSE** on success - temporary password that can be used to login.
    ```json
    {
        "tmpPassword": "DnOApt"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - wrong or old recovery code.
    ```json
    "Wrong recovery code."
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - empty JSON, no JSON body sent or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

### `POST /register`
* **REQUEST**
    ```json
    {
        "name" : "jakub"
        "surname" : "usyk"
        "email" : "mail@mail.com"
        "password" : "123456789"
    }
    ```
* **RESPONSE** on success - user is added to the database.
    ```json
    {
        "User added"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - if incorrect number of fields or fields values are empty (or have only white characters).
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - name or surname consits of non-alphabetic characters.
    ```json
    "Bad name or surname"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - if email format is incorrect.
    ```json
    "Wrong email"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - when email is already present in the database.
    ```json
    "Email in use"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - password has less than 8 characters (after removing white characters).
    ```json
    "Password too short"
    ````
    `STATUS_CODE: 400`


* **Przykładowe dodanie usera.**

![275793147_354090973341824_2404746974410104060_n](https://user-images.githubusercontent.com/79663818/163289354-66809520-aa55-4cd8-9424-38629717bbf1.png)

### `GET /getUserDetails`
This endpoint is used to get all user details using it's email.
* **REQUEST**
    ```json
    {
        "email" : "mail@mail.com"
    }
    ```
* **RESPONSE** on success
    ```json
    {
        "email": "ankiette22@gmail.com",
        "name": "Jan",
        "surname": "Nowak",
        "picture": "http://localhost:8080/public/img/profiles/default_picture.png",
        "created": 6,
        "attended": 4
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - User not found.
    ```json
    "User not found"
    ````
    `STATUS_CODE: 404`

### `POST /setUserDetails`
Zmienia dane użytkownika tj. imię i nazwisko, ale może również zmienić hasło.
Kiedy użytkownik chce zmienić swoje dane, przechodzi do widoku `Account`. Pola formularza tj. imię i nazwisko są domyślnie uzupełnione aktualnymi danymi. Jeśli użytkownik chce je zmienić, podaje nowe dane i klika przycisk `Confirm changes`. Aby zmiany zostały zapisane, użytkownik musi podać hasło. Użytkownik może również ustawić nowe hasło. Wówczas uzupełnia również inputy dotyczące nowego hasła. Walidacja, czy `New password` i `Confirm new password` są zgodne odbywa się po stronie frontendu.

* **REQUEST** - minimalny request. Zmienia tylko imię i nazwisko użytkownika. 
    ```json
    {
        "email": "mail@mail.com",
        "password": "tajnehaslo",
        "name": "Jan",
        "surname": "Kowalski"
    }
    ```

* **REQUEST** - zmienia również hasło użytkownika. 
    ```json
    {
        "email": "mail@mail.com",
        "password": "tajnehaslo",
        "name": "Jan",
        "surname": "Kowalski",
        "new_password" : "noweTajneHaslo"
    }
    ```
* **RESPONSE** on success - User's details or password changed. Returns new user's data.
    ```json
    {
        "email": "mail@mail.com",
        "name": "Jan",
        "surname": "Kowalski",
        "picture": "http://localhost:8080/public/img/profiles/default_picture.png"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - Bad request. Empty or wrong request JSON fields.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - Wrong email or password. E.g. when user provides wrong password.
    ```json
    "Wrong email or password"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - Wrong name or surname. Name or surname contains inappropriate characters.
    ```json
    "Wrong name or surname"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - New password is too short. At least 8 chars.
    ```json
    "Password too short"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - user not found.
    ```json
    "User not found"
    ````
    `STATUS_CODE: 400`

### `POST /setProfilePicture`
Umożliwia dodanie zdjęcia profilowego dla użytkownika.

**Uwaga!** Request musi być wysyłany jako `multipart/form-data`, a nie raw JSON. Nie wiem jak sprawa wygląda w react, albo w tej bibliotece Axios, ale zwykłe wysyłanie formularzy z html o typie `multipart/form-data` na `action=localhost:8080/setProfilePicture` powinno zadziałać. Atrybut **name** inputa ze zdjęciem musi mieć wartość *picture* tak jak poniżej:
    
    <input type="file" name="picture">
    
Najprawdopodobniej to i tak będzie załatwiane jakimiś labelkami. Myślałem, żeby użytkownik po kliknięciu w swoje zdjęcie w widoku `Account` miał możliwość uploadowania nowego zdjęcia profilowego.

**Uwaga!!** Konieczne jest również wysłanie emaila użytkownika metodą POST. Najlepiej to zrobić ukrytym inputem o defaultowej wartości, którą jest adres email użytkownika. Wymagane w celu werfyfikacji, jakiemu użytkownikowi dodajemy zdjęcie profilowe.

Poniżej scrrenshot z request wykonanego przez postmana.
![Zrzut ekranu z 2022-04-15 22-56-12](https://user-images.githubusercontent.com/77672649/163631194-bf079258-8365-4773-8fa0-6a4e95177019.png)


* **RESPONSE** on success - new user's data with new profile picture path.
    ```json
    {
        "email": "jan.kowalski@ankiette.com",
        "name": "Jan",
        "surname": "Kowalski",
        "picture": "http://localhost:8080/public/img/profiles/picture_6259ddf079f4f.jpeg"
    }
    ````
    `STATUS_CODE: 200`


* **RESPONSE** on failure - user not found.
    ```json
    "User not found"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - file too large.
    ```json
    "File too large"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - file type not supported - only `jpeg` and `png`.
    ```json
    "File type not supported"
    ````
    `STATUS_CODE: 400`

### `POST /addForm`
* **REQUEST**
    ```json
    {
        "email" : "ankiette22@gmail.com",
        "title" : "Super ankieta",
        "startDate" : "22-06-2022 12:00:00",
        "endDate" : "22-07-2022 12:00:00"
    }
    ```

* **RESPONSE** on success - form created.
    ```json
    {
        "code": "5enq3gHM"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - empty JSON, sent no JSON body or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - no user with such email.
    ```json
    "User does not exist"
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - wrong start or end dates: either startDate or endDate is prior to current time or endDate is prior to startDate.
    ```json
    "Email could not be send."
    ````
    `STATUS_CODE: 400`

### `POST /addQuestions`
* **REQUEST**
    ```json
    {
        "formCode" : "mCQgm8oA",
        "questions" : 
        [
            {
                "type" : 1,
                "body" :
                {
                    "content" : "Czy spotkałeś się kiedyś z przemocą w szkole?",
                    "required" : true,
                    "answers" : ["tak", "nie"]
                }
            },
            {
                "type" : 4,
                "body" :
                {
                    "content" : "Jeśli zaznaczyłeś tak, opisz jaką formę przybrała ta przemoc.",
                    "required" : false
                }
            },
            {
                "type" : 2,
                "body" :
                {
                    "content" : "Zaznacz wszystkie miejsca, w których byłeś świadkiem przemocy.",
                    "required" : false,
                    "answers" : ["szkoła", "osiedle", "dom"]
                }
            },
            {
                "type" : 3,
                "body" :
                {
                    "content" : "Opisz krótko jakie działania chciałbyś zobaczyć przeciw przemocy.",
                    "required" : true
                }
            }
        ]
    }
    ```

* **RESPONSE** on success - questions added.
    ```json
    "Questions added"
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - empty JSON, sent no JSON body or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - sent no form code.
    ```json
    "Empty form code"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - no form of such code.
    ```json
    "Form of such code does not exist"
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - JSON of question in questions list is empty.
    ```json
    "Question not sent"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - question type or body was not sent.
    ```json
    "Question type or body not sent"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - question content or information about requirement of answering question was not sent.
    ```json
    "Question content or required checkbox not sent"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - answers were not sent with question type that requires them.
    ```json
    "Answers to question not sent"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - wrong question type was sent.
    ```json
    "Wrong question type"
    ````
    `STATUS_CODE: 400`

### `POST /getAllForms`
* **REQUEST**
    ```json
    {
        "email" : "ankiette22@gmail.com"
    }
    ```

* **RESPONSE** on success - all forms returned.
    ```json
    {
        "created": [
        {
            "title": "Super ankieta 1",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "bmN8MYQw",
            "attended": 0
        },
        {
            "title": "Super ankieta 5",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "jZJwNgiG",
            "attended": 0
        },
        {
            "title": "Super ankieta 4",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "vIJ5awvO",
            "attended": 0
        },
        {
            "title": "Super ankieta",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "r6lnIbNG",
            "attended": 4
        }
    ],
    "attended": [
        {
            "title": "Super ankieta",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "r6lnIbNG"
        },
        {
            "title": "Super ankieta",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "r6lnIbNG"
        },
        {
            "title": "Super ankieta",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "r6lnIbNG"
        },
        {
            "title": "Super ankieta",
            "startDate": "2022-06-22 12:00:00",
            "endDate": "2022-07-22 12:00:00",
            "code": "r6lnIbNG"
        }
    ]
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - empty JSON, sent no JSON body or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - there is no user of sent email in database.
    ```json
    "No user of such email"
    ````
    `STATUS_CODE: 404`

### `GET /getForm`
* **REQUEST**
    ```json
    {
        "code": "r6lnIbNG"
    }
    ```

* **RESPONSE** on success - returns form with questions.
    ```json
    {
        "title": "Super ankieta", 
        "questions": [
            {
                "type": 1,
                "body": {
                    "content": "Czy spotkałeś się kiedyś z przemocą w szkole?",
                    "required": true,
                    "answers": [
                        "tak",
                        "nie"
                    ]
                }
            },
            {
                "type": 4,
                "body": {
                    "content": "Jeśli zaznaczyłeś tak, opisz jaką formę przybrała ta przemoc.",
                    "required": false
                }
            },
            {
                "type": 2,
                "body": {
                    "content": "Zaznacz wszystkie miejsca, w których byłeś świadkiem przemocy.",
                    "required": false,
                    "answers": [
                        "szkoła",
                        "osiedle",
                        "dom"
                    ]
                }
            },
            {
                "type": 3,
                "body": {
                    "content": "Opisz krótko jakie działania chciałbyś zobaczyć przeciw przemocy.",
                "required": true
                }
            }
        ]
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - empty JSON, sent no JSON body or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - no form of such code.
    ```json
    "Form does not exist"
    ````
    `STATUS_CODE: 404`

### `POST /addAnswers`
* **REQUEST**
    ```json
    {
        "email": "ankiette22@gmail.com", 
        "formCode" : "r6lnIbNG",
        "answers" : 
        [
            "tak",
            "Kolega dał mi w morde :(((((((",
            ["szkoła", "osiedle"],
            "Kampania edukacyjna przeciw przemocy"
        ]
    }
    ```

There is no need to send email. In such case there will be no attendance noted, but answers will be added to database.

* **RESPONSE** on success - answers added and optionally attendance noted.
    ```json
    "Answers noted"
    ````
    `STATUS_CODE: 200`

* **RESPONSE** on failure - empty JSON, sent no JSON body or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - no form of such code.
    ```json
    "Form does not exist"
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - no user of such email.    
    ```json
    "User not found"
    ````
    `STATUS_CODE: 404`

### `GET /getAnswers`
* **REQUEST**
    ```json
    {
        "email": "ankiette22@gmail.com",
        "formCode": "r6lnIbNG"
    }
    ```

* **RESPONSE** on success - returns all answers, either counted or all text.
    ```json
    [
        {
            "type": 1,
            "content": "Czy spotkałeś się kiedyś z przemocą w szkole?",
            "answers": [
                ["tak", 2],
                ["nie", 0]
            ]
        },
        {
            "type": 4,
            "content": "Jeśli zaznaczyłeś tak, opisz jaką formę przybrała ta przemoc.",
            "answers": [
                "Kolega dał mi w morde :(((((((",
                "Kolega dał mi w morde :((((((("
            ]
        },
        {
            "type": 2,
            "content": "Zaznacz wszystkie miejsca, w których byłeś świadkiem przemocy.",
            "answers": [
                ["osiedle", 2],
                ["szkoła", 2],
                ["dom", 0]
            ]
        },
        {
            "type": 3,
            "content": "Opisz krótko jakie działania chciałbyś zobaczyć przeciw przemocy.",
            "answers": [
                "Kampania edukacyjna przeciw przemocy",
                "Kampania edukacyjna przeciw przemocy"
            ]
        }
    ]
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - empty JSON, sent no JSON body or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - no form of such code or selected user is not permitted to view answers to this particular form.
    ```json
    "Form does not exists or user is not permitted to view results"
    ````
    `STATUS_CODE: 403`

### `POST /removeForm`
* **REQUEST**
    ```json
    {
        "email": "ankiette22@gmail.com",
        "formCode": "r6lnIbNG"
    }
    ```

* **RESPONSE** on success
     ```json
    {
        "code": "aaaaaaaa"
    }
     ```
    `STATUS_CODE: 200`
* **RESPONSE** on failure - no form connected to the code
    ```json
    "Wrong code!"
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - user is not an owner of the form
    ```json
    "Unauthorized!"
    ````
    `STATUS_CODE: 401`

* **RESPONSE** on failure - empty JSON, no JSON body sent or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`