# 🏪 General Store Management System

A comprehensive C++ inventory management application with smart pointers, persistent storage, and professional order processing.

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Smart Pointers](https://img.shields.io/badge/Memory-Smart%20Pointers-blue.svg)
![Data Persistence](https://img.shields.io/badge/Storage-Binary-green.svg)
![Exception Safe](https://img.shields.io/badge/Safety-Exception%20Handling-red.svg)

<div align="center">

![Store Management](https://img.shields.io/badge/Store-Management%20System-purple?style=for-the-badge)
![Inventory](https://img.shields.io/badge/Inventory-Tracking-orange?style=for-the-badge)
![Receipt System](https://img.shields.io/badge/Receipt-Generation-yellow?style=for-the-badge)

</div>

---

## ✨ Key Features

### 🛍️ **Product Management**
- ➕ Add products with ID, name, quantity & price
- 📊 Real-time inventory display with formatted tables
- 🔍 Smart product search using standard algorithms
- 💾 Automatic binary file persistence

### 🛒 **Order Processing**
- 🛍️ Interactive shopping cart system
- 📝 Professional receipt generation
- ⚠️ Stock validation & insufficient inventory alerts
- 💰 Real-time total calculation

### 🏗️ **Technical Excellence**
- 🔒 **Smart Pointers** - Automatic memory management
- 🛡️ **Exception Handling** - Comprehensive error recovery
- 🎯 **Modern C++** - RAII principles & move semantics
- 💡 **Clean Architecture** - Separation of concerns

---

## 🚀 Quick Start

```bash
# Compile the application
g++ -o store_manager store_manager.cpp

# Run the system
./store_manager
```

---

## 📱 User Interface

### Main Menu
```
===== Store Management System =====
1. Add Product
2. View Inventory
3. Process Order
4. Exit
```

### Sample Inventory Display
```
----------------------------------------------------------------------
ID              Name                    Quantity   Price
----------------------------------------------------------------------
P001            Laptop Computer          15        $999.99
P002            Wireless Mouse           45        $29.99
P003            USB Cable                100       $9.99
P004            Monitor Stand            20        $79.99
----------------------------------------------------------------------
```

---

## 🏗️ System Architecture

### **Product Class**
```cpp
class Product {
    // Properties
    string id, name;
    int quantity;
    double price;
    
    // Methods
    string getId() const
    string getName() const
    int getQuantity() const
    double getPrice() const
    void display() const
}
```

### **Inventory Class**
```cpp
class Inventory {
    vector<unique_ptr<Product>> products;
    
    // Core Functions
    void addProduct()
    void displayALL() const
    Product* findProduct(const string& id)
    void processOrder()
}
```

### **StoreManager Class**
```cpp
class StoreManager {
    Inventory inventory;
    
    void showMenu() // Main interface controller
}
```

---

## 💼 Business Features

### 📦 **Product Operations**
| Feature | Description | Validation |
|---------|-------------|------------|
| **Add Product** | Create new inventory items | ID uniqueness, valid data types |
| **View Inventory** | Display all products with formatting | Shows formatted table |
| **Search Product** | Find items by ID | Returns pointer or nullptr |

### 🛍️ **Order Processing**
| Feature | Description | Safety Checks |
|---------|-------------|---------------|
| **Shopping Cart** | Add multiple items to purchase | Stock validation |
| **Receipt Generation** | Professional formatted bill | Real-time totals |
| **Inventory Update** | Automatic stock reduction | Prevents negative inventory |

---

## 🔧 Technical Highlights

### **Memory Management**
- ✅ **Smart Pointers** - `unique_ptr<Product>` prevents memory leaks
- ✅ **RAII Design** - Automatic resource cleanup
- ✅ **Move Semantics** - Efficient object transfers

### **Data Persistence**
```cpp
// Binary file storage
void saveToFile() {
    ofstream file(filename, ios::binary);
    for (const auto& product : products) {
        file << product->getId() << " " 
             << product->getName() << " " 
             << product->getQuantity() << " " 
             << product->getPrice() << "\n";
    }
}
```

### **Exception Safety**
```cpp
try {
    switch (choice) {
        case 1: inventory.addProduct(); break;
        case 2: inventory.displayALL(); break;
        case 3: inventory.processOrder(); break;
    }
} catch (const exception& e) {
    cerr << "Error: " << e.what() << endl;
    cin.clear();
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
}
```

---

## 📊 Sample Order Receipt

```
--------------------------------------------------
Product                 Qty      Price        Total
--------------------------------------------------
Laptop Computer         1        $999.99      $999.99
Wireless Mouse          2        $29.99       $59.98
USB Cable               5        $9.99        $49.95
--------------------------------------------------
                                          TOTAL: $1109.92
--------------------------------------------------
Thank you for your purchase!
```

---

## 🎯 Use Cases

- 🏪 **Retail Stores** - Inventory tracking & sales processing
- 📦 **Warehouses** - Product management & stock monitoring  
- 🛒 **Point of Sale** - Customer order processing
- 📊 **Small Business** - Simple ERP system
- 🎓 **Educational** - OOP & C++ learning project

---

## 🛠️ Build Requirements

- **Compiler**: GCC 7.0+ / Clang 5.0+ / MSVC 2017+
- **C++ Standard**: C++11 or higher
- **Libraries**: iostream, fstream, vector, memory, algorithm, limits, iomanip
- **Platform**: Windows, Linux, macOS

---

## 📁 Project Structure

```
store_manager.cpp          # Main application
├── Product class         # Product data model
├── Inventory class       # Inventory management
├── StoreManager class    # User interface controller
└── File I/O             # Binary persistence
```

---

## 🌟 Advanced Features

- 🔍 **Smart Search** - Uses `find_if` algorithm for efficient product lookup
- 🎨 **Professional UI** - Formatted tables with `iomanip` manipulators
- 🛡️ **Input Validation** - Comprehensive error checking
- 💾 **Auto-Save** - Inventory automatically saved on exit
- 🎯 **Type Safety** - Template-based smart pointers

---

<div align="center">

**[⬆️ Back to Top](#-general-store-management-system)**

*Built with ❤️ using modern C++ practices*

</div>
