This wikipage will present the Locations feature design.

# What is a location in the SmartMarket perspective
Location it's a coordinate of a shelf product.

The location describes with: passage, side of the passage (left or right) and shelf (the height).
Defining an appropriate location for every product, it's a good way of monitoring the market status.
Also the fact that products are located, able to help the customers to get sense of orientation while doing their shopping with our smart app.

## SmartMarket map model
***--- coming soon map 3D view ---***

**Map Description:** 
The SmartMarket is mapped with blocks of shelfs. Every block has one coordinate (x,y) and also height attribute (= number of selfs 'floor'). 
The mapping of the SmartMarket is done in cooperation between the Market owners and SmartMarket engineers, prior to the beginning of the SmartMarket daily functionality use.
 
## Locations Functionality
Locations feature serves both sides of the SmartMarket clients: Employees and Customers.
### Place Product On Shelf
An employee (worker/manager) can place a product package on a shelf using Locations functionality.

**employee.PlaceProductPackageOnShelf() - Work Flow**
[![worker.PlaceProductPackageOnShelf()(1).png](https://s4.postimg.org/5fiu2b8wt/worker.Place_Product_Package_On_Shelf_1.png)](https://*postimg.org/image/6uker19zt/)

### Navigate to product
A customer can navigate to a product on a shelf using Locations functionality.
[![Customer.Navigate().png](https://s24.postimg.org/63zhdo1bp/Customer.Navigate.png)](https://postimg.org/image/6ti9q11v5/)