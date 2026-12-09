# Feature: Booking Flow
## Use Case: Pay for booking

[Основними учасниками є User (користувач) та Booking System (система бронювання), яка взаємодіє з платіжним сервісом для обробки оплати. Діаграма відображає процес оплати бронювання готелю: від переходу користувача на сторінку оплати та введення платіжних даних до підтвердження бронювання й надсилання email. Також передбачено альтернативні сценарії у випадках некоректних платіжних даних або відхилення платежу.]

```mermaid
flowchart TD
    A([Start]) --> B[User proceeds to payment page]
    B --> C[System displays final booking price including taxes]
    C --> D[System displays accepted payment methods]
    D --> E[User selects preferred payment method]
    E --> F[User provides payment details]
    F --> G[User confirms payment]
    G --> H{Payment details valid?}

    H -->|No| I[System displays invalid payment details error]
    I --> J[User corrects payment details]
    J --> F

    H -->|Yes| K[System submits payment]
    K --> L{Payment successful?}

    L -->|No| M[System displays payment unsuccessful error]
    M --> N[System recommends retrying or selecting another payment method]
    N --> E

    L -->|Yes| O[System confirms successful payment]
    O --> P[System updates booking status to Confirmed]
    P --> Q[System sends booking confirmation via email]
    Q --> R([End])

```
