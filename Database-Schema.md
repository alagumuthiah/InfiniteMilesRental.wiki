
## Users 

| Column Name    | DataType      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| firstName      | VAR CHAR      |                  |
| lastName       | VAR CHAR      | NOT NULL, UNIQUE |
| email          | VAR CHAR      | NOT NULL         |
| hashedPassword | VAR CHAR      | NOT NULL         |
| loginMethod    | ENUM          | NOT NULL         |

- `User` hasMany relationship with `Bookings`
- `User` hasMany relationship with `Reviews`

## Suppliers

| Column Name    | DataType      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| name           | VAR CHAR      | NOT NULL         |
| description    | VAR CHAR      | NOT NULL         |

- `Suppliers` hasOne relationship with `pricing`
- `Suppliers` hasMany relationship with `Cars`
- `Suppliers` hasMany relationship with `Reviews`

## Location
| Column Name   | DataType  | Constraints  |
|---------------|-----------|--------------|
| id            | INTEGER   | PK, NOT NULL |
| name          | VARCHAR   | NOT NULL     |
| latitude      | NUMERIC   | NOT NULL     |
| longitude     | NUMERIC   | NOT NULL     |

- `Location` hasMany relationship with `Cars`
- `Location` hasMany relationship with `pricings`

## Categories

| Column Name   | DataType  | Constraints  |
|---------------|-----------|--------------|
| id            | INTEGER   | PK, NOT NULL |
| category      | ENUM      | NOT NULL     |
| subcategory   | ENUM      | NOT NULL     |
| seats         | INTEGER   | NOT NULL     |

## Pricing

| Column Name   | DataType  | Constraints  |
|---------------|-----------|--------------|
| id            | INTEGER   | PK, NOT NULL |
| categoryId    | INTEGER   | NOT NULL, FK |
| supplierId    | INTEGER   | NOT NULL, FK |
| locationId    | INTEGER   | NOT NULL, FK |
| price         | INTEGER   |              |
| protectionCost| INTEGER   |              |

## Cars

| Column Name   | DataType  | Constraints  |
|---------------|-----------|--------------|
| id            | INTEGER   | PK, NOT NULL |
| categoryId    | INTEGER   | NOT NULL, FK |
| supplierId    | INTEGER   | NOT NULL, FK |
| locationId    | INTEGER   | NOT NULL, FK |
| name          | VARCHAR   | NOT NULL     |
| gear          | ENUM      |              |
| images        | VARCHAR   |              |

- `Car` belongsTo relationship with `Category`
- `Car` belongsTo relationship with `Supplier`
- `Car` belongsTo relationship with `Location`
- `Car` belongsTo relationship with `Booking`

## Bookings

| Column Name    | DataType  | Constraints  |
|----------------|-----------|--------------|
| id             | INTEGER   | PK, NOT NULL |
| email          | VARCHAR   | NOT NULL     |
| userId         | INTEGER   | NOT NULL, FK |
| pickupLocation | VARCHAR   | NOT NULL     |
| pickupTime     | DATETIME  | NOT NULL     |
| dropLocation   | VARCHAR   | NOT NULL     |
| dropTime       | DATETIME  | NOT NULL     |
| carId          | INTEGER   | NOT NULL, FK |
| categoryId     | INTEGER   | NOT NULL, FK |
| status         | ENUM      | NOT NULL     |
| protected      | BOOLEAN   |              |
| cost           | NUMERIC   | NOT NULL     |
| paymentMethod  | ENUM      |              |

- `Bookings` hasOne relationship with `Category`
- `Bookings` hasOne relationship with `Car`
- `Bookings` belongsTo relationship with `User`

## Reviews

| Column Name   | DataType  | Constraints  |
|---------------|-----------|--------------|
| id            | INTEGER   | PK, NOT NULL |
| userId        | INTEGER   | NOT NULL, FK |
| categoryId    | INTEGER   | NOT NULL, FK |
| supplierId    | INTEGER   | NOT NULL, FK |
| starReview    | ENUM      | NOT NULL     |
| valueForMoney | ENUM      | NOT NULL     |
| cleanliness   | ENUM      | NOT NULL     |
| condition     | ENUM      | NOT NULL     |
| pickUpSpeed   | ENUM      | NOT NULL     |

- `Reviews` belongsTo relationship with `User`
- `Reviews` belongsTo relationship with `Category`
