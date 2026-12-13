# FoodBike Desktop

FoodBike is a JavaFX desktop application for managing food orders and deliveries across Bangladesh. It connects customers, restaurant owners, delivery bikers, and administrators through separate dashboards, from restaurant registration through delivery and review.

## Features by role

| Role | What you can do |
| --- | --- |
| **Customer** | Browse restaurants, search by name, filter by division, view menus, add items to a cart, choose a payment method, track orders, and review completed deliveries. |
| **Restaurant owner** | Apply to register a restaurant. After approval, manage restaurant information and menu items, set prices and availability, and move incoming orders through preparation to pickup. |
| **Delivery biker** | View orders ready for pickup, filter by division, accept a delivery, and mark it as delivered. |
| **Administrator** | Review and approve or reject restaurant applications, manage restaurants and menus, and view timestamped administrative action logs. |

## How an order moves through FoodBike

1. A customer selects menu items and submits the order with a payment method. Checkout offers options including cash on delivery, bKash, and Nagad.
2. The restaurant confirms the order, prepares it, and marks it ready for pickup.
3. A biker accepts the delivery and updates its status when it is delivered.
4. The customer can revisit the order in their history and submit a rating and review.

The order lifecycle includes **Pending**, **Confirmed**, **Preparing**, **Ready**, **Delivered**, and **Cancelled**. Unconfirmed orders can be cancelled automatically after a timeout.

## Regional coverage and storage

- Restaurant browsing covers all **eight divisions of Bangladesh**, with location data for **64 districts**. Approved restaurants receive division-based IDs.
- The app stores users, restaurants, applications, orders, reviews, and administrative actions across sessions using Java serialization. The repository includes local `.dat` files such as `restaurants.dat`, `orders.dat`, and `reviews.dat`.

## Run locally

Install **JDK 25** and make sure `JAVA_HOME` points to it. The project uses **JavaFX**, **Maven**, and the included Maven Wrapper.

```bash
git clone https://github.com/nijhum682/FoodBike.git
cd FoodBike
```

On Windows PowerShell:

```powershell
.\mvnw.cmd clean javafx:run
```

On macOS or Linux:

```bash
./mvnw clean javafx:run
```

In IntelliJ IDEA, open the root [pom.xml](pom.xml) as a Maven project, select JDK 25, and run the Maven goal `javafx:run`.

## Project layout

| Path | Contents |
| --- | --- |
| [src/main](src/main) | Application code and resources for the JavaFX interface |
| [pom.xml](pom.xml) | Dependencies, Java compiler settings, and JavaFX launch configuration |
| `mvnw`, `mvnw.cmd` | Maven Wrapper scripts |
| `*.dat` | Local application data |
