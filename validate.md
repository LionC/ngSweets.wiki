The `validate` directive is an attribute directive to make custom form validation easier. The native angular way to do custom form validation is rather confusing for new people and even after being understood, produces hard-to-read boilerplate code. `validate` takes care of that boilerplate for you.

The `validate` attribute expects you to pass it a function, which takes a value and returns an object with any number of properties (with names matching the message-names for `ngMessages`) containing boolean values, with `true` meaning valid (aka "not violating") and `false` meaning invalid (aka "violating").

Let's say we have a password input and we want to enforce some password guidelines, displaying messages to the user to show the guidelines the current input is violating. Let's say the guidelines are:

* Contains at least one upper case letter
* Contains at least one lower case letter
* Contains at least one number
* Is at least 8 characters long

Angular already takes care of the last rule for us. Simply add `min-length="8"` to the input. We have to implement the other three ourselves. So we need a function that takes a password and returns an object with three properties, one for each rule:

    function validatePassword(password) {
        return {
            containsUpperCase: password.toLowerCase() !== password,
            containsLowerCase: password.toUpperCase() !== password,
            containsNumber: /\d/.test(password)
        };
    }

Now we just need to add `validate` to the password input field and pass our `validatePassword` function to it. The property names of the returned object will be available on the `$error` object of the input field, ready to be used with e.g. `ngMessages`:

    <form name="someForm">
        <input min-length="8" type="password" name="password" validate="validatePassword">
        <div ng-messages="someForm.password.$error">
            <div ng-message="containsUpperCase">Password must contain at least one upper case letter</div>
            <div ng-message="containsLowerCase">Password must contain at least one lower case letter</div>
            <div ng-message="containsNumber">Password must contain at least one number</div>
            <div ng-message="minLength">Password must be at least 8 characters long</div>
        </div>
    </form>

(For the sake of an easy example I am assuming that `validatePassword` is deifned in the current `scope`,  not using `controllerAs`-syntax. You should be using `controllerAs`!)

