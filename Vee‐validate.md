Vereisten:
Velden in het formulier:

Naam: Vereist veld (minimaal 3 tekens).
E-mailadres: Vereist veld, moet een geldig e-mailadres zijn.
Wachtwoord: Vereist veld, moet minimaal 8 tekens bevatten en een hoofdletter en een cijfer bevatten.
Bevestig wachtwoord: Vereist veld, moet gelijk zijn aan het wachtwoord.
Geboortedatum: Vereist veld, moet een geldige datum zijn (minimum leeftijd van 18 jaar).
Akkoord met de voorwaarden: Vereist veld, de gebruiker moet akkoord gaan met de algemene voorwaarden.

```
<template>
    <div>
        <h1>Registratie formulier</h1>
        <Form :validation-schema="schema" @submit="handleSubmit">
            <div>
                <label for="name">Name:</label>
                <Field name="name" type="text" id="name"></Field>
                <ErrorMessage name="name"></ErrorMessage>
            </div>

            <div>
                <label for="email">Email:</label>
                <Field name="email" id="email"/>
                <ErrorMessage name="email" />
            </div>

            <div>
                <label for="password">Wachtwoord:</label>
                <Field name="password" id="password" type="password"/>
                <ErrorMessage name="password" />
            </div>

            <div>
                <label for="confirmPassword">Wachtwoord bevestiging:</label>
                <Field name="confirmPassword" id="confirmPassword" type="password"/>
                <ErrorMessage name="confirmPassword" />
            </div>

            <div>
                <label for="birthdate">Geboortedatum: </label>
                <Field name="birthdate" id="birthdate" type="date"/>
                <ErrorMessage name="birthdate" />
            </div>

            <div>
                <label for="service">Voorwaarden: </label>
                <Field name="service" id="service" type="checkbox"/>
                <ErrorMessage name="service" />
            </div>

            <button type="submit">Send</button>
        </Form>

        <div>
            {{ data }}
        </div>
    </div>    
</template>

<script setup>
    import {Form, Field, ErrorMessage} from 'vee-validate';
    import * as Yup from 'yup';
    import {ref} from 'vue'

    const data = ref({});

    const today = new Date();
    const eighteenYearsAgo = new Date(today.getFullYear() - 18, today.getMonth(), today.getDate());


    const schema = Yup.object({
        name: Yup.string().required(),
        email: Yup.string().required().email(),
        password: Yup.string().required().min(8)
        .matches(/[A-Z]/, 'Moet minstens één hoofdletter bevatten')
        .matches(/[0-9]/),
        confirmPassword: Yup.string()
        .required()
        .oneOf([Yup.ref('password')], 'Wachtwoorden moeten overeenkomen'),
        birthdate: Yup.date().required().max(eighteenYearsAgo, 'Je moet minimaal 18 jaar zijn'),
        service: Yup.boolean()
        .oneOf([true], 'Je moet de voorwaarden accepteren'),
    
    })

    const handleSubmit = (value) => {
        console.log(value);
        data.value = value
    }

</script>


<style>
span{
    color: red;
}
</style>
```

Extra for zipcodes:
    .matches(/^[a-z]{4}[0-9]{2}$/, 'License must be 4 lowercase letters followed by 2 digits')

Extra for select:
```
<template>
    <label for="kilometrage"></label>
    <Field as="select" id="kilometrage" name="kilometrage">
        <option value="0 t/m 7500 KM">0 t/m 7500 KM</option>
        <option value="7500 t/m 10000 KM" selected>7500 t/m 10000 KM</option>
    </Field>
    <ErrorMessage name="kilometrage"></ErrorMessage>
</template>


<script setup lang="ts">
import { ErrorMessage, Field } from 'vee-validate';


</script>
```