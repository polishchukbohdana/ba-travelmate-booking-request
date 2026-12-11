# Feature: Booking Flow
## Use Case: Pay for booking

[Основними учасниками є User (користувач) та Booking System (система бронювання), яка взаємодіє з платіжним сервісом для обробки оплати. Діаграма відображає процес оплати бронювання готелю: від переходу користувача на сторінку оплати та введення платіжних даних до підтвердження бронювання й надсилання email. Також передбачено альтернативні сценарії у випадках некоректних платіжних даних або відхилення платежу.]

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant BS as Booking System
    participant PG as Payment Gateway

    User->>BS: Proceed to payment page
    BS-->>User: Display final booking price including taxes
    BS-->>User: Display accepted payment methods

    loop Until payment is successful
        User->>BS: Select payment method
        User->>BS: Provide payment details
        User->>BS: Confirm payment

        BS->>PG: Submit payment request

        alt Invalid payment details
            PG-->>BS: Return invalid details response
            BS-->>User: Display invalid payment details error
            User->>BS: Submit corrected payment details

        else Payment declined
            PG-->>BS: Return declined payment response
            BS-->>User: Display payment unsuccessful error
            BS-->>User: Recommend retrying or selecting another method
            User->>BS: Retry payment or select another method

        else Payment successful
            PG-->>BS: Return successful payment response
            BS-->>User: Confirm successful payment
            BS->>BS: Update booking status to Confirmed
            BS-->>User: Send booking confirmation via email
        end
    end
```
