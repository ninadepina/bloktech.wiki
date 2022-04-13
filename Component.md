Pawfinder a matching application for foster pets to find their new home. The application is now only suitable for desktop. The application uses ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)(with Handlebars), ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) and ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E).

---

## HTML
blabla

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
When registering an account, it is important to fill in every input field. To make sure every user does that, a JavaScript file checks that when the [Sign In] button is pressed.
```javascript
// if emailaddress meets all requirements
function regex(email) {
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

The blue parts make sure every characters before and after the '@' are correct, the grey part makes sure the email address contains an '@' and the orange part makes sure the email address ends with a '.' and after the '.' contains 2 or more letters.

-

### API
See [here](https://github.com/ninadepina/bloktech/wiki/Progressive-Enhancement#web-api-i-actually-used)


---

### Source
- Pop, F. (n.d.). _Form Validation - #073 of #100Days100Projects._ CodePen. https://codepen.io/FlorinPop17/pen/OJJKQeK
