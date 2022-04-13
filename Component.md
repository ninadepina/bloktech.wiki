Pawfinder a matching application for foster pets to find their new home. The application is now only suitable for desktop. The application uses HTML5(with Handlebars), CSS3 and JavaScript.

---

## HTML
I am using HTML with Handlebars. This results in the following folder structure:

![Views Folder Structure](https://user-images.githubusercontent.com/89778503/163197931-350e9d0b-db98-4534-9f53-a00e777b26b3.png)

The `main.handlebars` file contains the HTML boilerplate. In all the other files a different body is being loaded.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="author" content="Nina Vens">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pawfinder: adopt a pet</title>
    {{!-- stylesheets --}}
    <link href="static/styles/style.css" rel="stylesheet"/>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;800&display=swap"/>
    {{!-- favicon --}}
    <link rel="shortcut icon" href="/static/images/favicon.ico" type="image/x-icon"/>
    {{!-- auto reload localhost --}}
    <script type="text/javascript" src="https://livejs.com/live.js"></script>
</head>
<body>

    {{{body}}}

    <script src="../../static/scripts/script.js"></script>
</body>
</html>
```

When using a header and/or footer, you create an extra folder called `partials` and add the `header.handlebars` and/or `footer.handlebars` in there. You will be able to use the header/footer in your files by placing `{{>header}}` above the <main> and/or `{{>footer}}` under the <main>.

### If loops in Handlebars
I use an if loop to display (or not to display) an error. It checks if there's an error, if the answer is yes it will show the error, otherwise it skips the loop.
```html
{{#if  messages.error}}
    <p class="error_message">{{ messages.error }}</p>
{{/if}}
```

### Getting data from the database
On my account page, I want to be able to display the users information. In the get route of this page I put the information I want to take with me to the page.
```javascript
app.get("/account", isLoggedIn, (req, res) => {
    res.render('account', {
        name: req.user.name,
        email: req.user.email
    });
});
```
Thereafter I show this information on the page.
```html
<main class="account">
    <section>
        <button>< back to previous page</button>
        <form>
            <h1>Account of <span>{{ name }}</span></h1>
            <label for="name">Name</label>
            <input type="text" name="name" id="name" value="{{ name }}">
            <label for="email">Email</label>
            <input type="email" name="email" id="email" value="{{ email }}">
            <input type="submit" value="Save">
        </form>
    </section>
</main>
```

---

## CSS
I use one stylesheet for my application, I would usually go for more stylesheets but because of the size of the application I chose to go with just one. I start my stylesheet with some global variables:
```css
*, *::after, *::before {
    box-sizing: border-box;  
    outline: none;
}
*::selection {
    background: var(--main-color-1);
	color: #fff;
}
  

:root {
	--main-color-1: #ff416c;
	--main-color-2: #fb5757;
	--bg: #fff;
	--font-color: #000;
	--font-color-overlay: #eee;
	--href-color: #333;
	--font-family: 'Montserrat', sans-serif;
}
@media (prefers-color-scheme: dark) {
    :root {
		--bg: #494949;
		--font-color: #eee;
		--href-color: #eee;
	}
}
```
Then some general CSS is declared:
```css
h1 {
	margin: 0;
	font-weight: bold;
	color: var(--font-color);
}

p {
	margin: 20px 0 30px;
	font-size: 14px;
	font-weight: 100;
	line-height: 20px;
	letter-spacing: 0.5px;
	color: var(--font-color);
}

span {
	font-size: 12px;
}
```
Under the general CSS, the page specific CSS is being declared: 
```css
/* INDEX PAGE */
.index h1 {
	font-size: 3em;
	color: var(--main-color-1);
}

/* REGISTER PAGE */
.register p {
	margin: 2em 0 0.5em 0;
}

/* ACCOUNT PAGE */
.account span {
	padding: 0 0.3em;
	font-size: 1em;
	color: #fff;
	background-color: var(--main-color-1);
}
```

### My CSS structure
`position` > `margin` > `padding` > `width` > `height` > `display` > everything related to `text` > everything related to `color` > stuff like `cursor` and `transform`

---

## JavaScript
When registering an account, it is important to fill in every input field. To make sure every user does that, a JavaScript file checks that when the [Sign In] button is pressed. You could also use `:valid` and `:invalid` to show the user if an input is filled in, but as you will see in a few seconds I also used something to check if the email address is valid, you're not able to check this with `:valid`.
```javascript
// if emailaddress meets all requirements
const regex = (email) => {
    return /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/.test(email);
}

// check if all input meet all requirements
const form_signup = document.querySelector("#form_signup");

if (form_signup) {
    form_signup.addEventListener("click", (e) => {
        const form_name = document.querySelector("#name");
        const form_email = document.querySelector("#email");
        const form_username = document.querySelector("#username");
        const form_password = document.querySelector("#password");
        const form_confirm_password = document.querySelector("#confirm_password");
        const form_pet_name = document.querySelector("#name_pet");
        const form_birthday = document.querySelector("#birthday");
        const form_breed = document.querySelector("#breed");

        if (form_name.value.length != 0 && regex(form_email.value) && form_password.value.length != 0 && form_password.value === form_confirm_password.value) {
            return
        } else {
            e.preventDefault()

            // check given name
            if (form_name.value.length != 0) {
                console.log("A name has been given");
                form_name.classList.remove("error");
            } else {
                console.log("No name has been given");
                form_name.classList.add("error");
            }

            // check given email
            if (form_email.value.length = 0) {
                console.log("No email has been given");
                form_email.classList.add("error");
            } else if (!regex(form_email.value)) {
                console.log("Given email is not valid");
                form_email.classList.add("error");
            } else {
                console.log("Email has been given");
                form_email.classList.remove("error");
            }

            // check given username
            if (form_username.value.length != 0) {
                console.log("A username has been given");
                form_username.classList.remove("error");
            } else {
                console.log("No username has been given");
                form_username.classList.add("error");
            }

            // check given password
            if (form_password.value.length != 0) {
                if (form_password.value === form_confirm_password.value) {
                    console.log("Passwords are the same");
                    form_password.classList.remove("error");
                    form_confirm_password.classList.remove("error");
                } else {
                    console.log("Passwords are NOT the same");
                    form_password.classList.add("error");
                    form_confirm_password.classList.add("error");
                }
            } else {
                console.log("No password has been given");
                form_password.classList.add("error");
                form_confirm_password.classList.add("error");
            }

            // check given petname
            if (form_pet_name.value.length != 0) {
                console.log("A petname has been given");
                form_pet_name.classList.remove("error");
            } else {
                console.log("No petname has been given");
                form_pet_name.classList.add("error");
            }

            // check given birthday
            if (form_birthday.value.length != 0) {
                console.log("A birthday has been given");
                form_birthday.classList.remove("error");
            } else {
                console.log("No birthday has been given");
                form_birthday.classList.add("error");
            }

            // check given breed
            if (form_breed.value.length != 0) {
                console.log("A breed has been given");
                form_breed.classList.remove("error");
            } else {
                console.log("No breed has been given");
                form_breed.classList.add("error");
            }
        }
    });
}
```
As you can see it checks if `item.value.length != 0`. There is one exception, the email address. When checking an email address, it uses something called a regular expression. Which is basically just a string of characters that specifies a search pattern in text. I will break down the regular expression I am using:

![Regular Expression Break Down](https://user-images.githubusercontent.com/89778503/163179571-79e46738-997c-47da-be8b-fbc74fde2045.png)
_Source of RegExp: https://codepen.io/FlorinPop17/pen/OJJKQeK_

The blue parts make sure every characters before and after the '@' are correct, the grey part makes sure the email address contains an '@' and the orange part makes sure the email address ends with a '.' and after the '.' contains 2 or more letters.


### How did I construct the Javascript file?
1. Start with the variables
```javascript
const back_button = document.querySelector('.account section > button')
// (names of the variables are in lower case and an underscore is used in between words)
```

2. Then the EventListener
```javascript
back_button.addEventListener("click", () => {
    history.back();
});
```


### Using an API
See [here](https://github.com/ninadepina/bloktech/wiki/Progressive-Enhancement#web-api-i-actually-used)

---

### Coding Standards
Can be found [here](https://github.com/ninadepina/bloktech/wiki/Coding-Standards)