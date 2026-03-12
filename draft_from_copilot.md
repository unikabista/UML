classDiagram
    class Customer {
        -String name
        -List~Order~ purchaseHistory
        +getName() String
        +getPurchaseHistory() List~Order~
        +addOrder(Order order)
    }
    
    class FoodItem {
        -String name
        -double price
        -String category
        -double popularityRating
        +getName() String
        +getPrice() double
        +getCategory() String
        +getPopularityRating() double
    }
    
    class Menu {
        -List~FoodItem~ items
        +addItem(FoodItem item)
        +removeItem(FoodItem item)
        +filterByCategory(String category) List~FoodItem~
        +getAllItems() List~FoodItem~
    }
    
    class Order {
        -List~FoodItem~ selectedItems
        -Customer customer
        +addItem(FoodItem item)
        +removeItem(FoodItem item)
        +calculateTotal() double
        +getItems() List~FoodItem~
    }
    
    Customer "1" -- "0..*" Order : places
    Order "1" o-- "*" FoodItem : contains
    Menu "1" o-- "*" FoodItem : holds