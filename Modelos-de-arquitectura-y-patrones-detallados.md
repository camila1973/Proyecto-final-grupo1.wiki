<img width="1421" height="1341" alt="TravelHub_Arquitectura_Completa drawio (1)" src="https://github.com/user-attachments/assets/71953b39-6c12-4a2a-949c-75deb0f1506c" />

## Modelo de dominio

```mermaid
classDiagram

class Partner {
  +UUID id
  +string name
  +PartnerType type
  +string country
  +string status
}

class User {
  +UUID id
  +string email
  +string password_hash
  +Role role
  +string country_code
  +boolean mfa_enabled
}

class Session {
  +UUID id
  +string token
  +datetime expires_at
}

class Permission {
  +UUID id
  +string resource
  +string action
}

class Property {
  +UUID id
  +string name
  +string type
  +string city
  +int stars
  +string status
}

class Room {
  +UUID id
  +string room_type
  +int capacity
  +decimal base_price_usd
  +int availability_count
}

class RoomRate {
  +UUID id
  +date date
  +decimal price
  +string currency
}

class Booking {
  +UUID id
  +date check_in
  +date check_out
  +int guests
  +decimal total_amount
  +string currency
  +BookingStatus status
}

class BookingChange {
  +UUID id
  +string change_type
  +json old_value
  +json new_value
  +datetime timestamp
}

class Cancellation {
  +UUID id
  +string reason
  +decimal refund_amount
  +datetime processed_at
}

class Transaction {
  +UUID id
  +decimal amount
  +string currency
  +string gateway
  +TransactionStatus status
  +string token_id
}

class Refund {
  +UUID id
  +decimal amount
  +string reason
  +datetime processed_at
}

Partner "1" --> "1..*" Property
Property "1" --> "1..*" Room
Room "1" --> "0..*" RoomRate

User "1" --> "0..*" Session
User "1" --> "0..*" Permission
User "1" --> "0..*" Booking

Booking --> Room
Booking "1" --> "0..*" BookingChange
Booking "1" --> "0..1" Cancellation
Booking "1" --> "1" Transaction

Transaction "1" --> "0..1" Refund
Partner "1" --> "0..*" User : employs
User "0..1" --> "1" Partner : belongs_to

```
