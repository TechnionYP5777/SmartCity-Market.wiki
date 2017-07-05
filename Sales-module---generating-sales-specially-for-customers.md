# Sales Suggestor
In sprint 4, we added the Sales module, an independent module that uses the store data and decides special sales for the customers.
In addition, the customer can offer sales to the system. The system examine the offer, and accept it or offer a different sale instead.

## How it works
### source of knowledge 
As mentioned above, the module is really not dependent. Thus, the server need to send it the data to analyze. According to that data, the module can start working. The data the module need is: History of shopping, Stock status, Expiration dates of products, catalog of all products, and when the module need to suggest/examine offer its need also the current user grocery list, and the product to offer sale for / the offer to examine.
Please note that the module will not offer sale each time requested (for obvious reasons)

### Extractor - Mining the data
At each suggestion, the module go over the data and extract basic "facts" (properties) from it, for example: The expired soon products, The most popular and least popular products in store, the number of buyers each month etc.
Those properties goes into "Deduction mechanism" for deducing sales from them.

### Deducer - Produce sales wisely
After the information has been refined into properties, the Dedcuder takes place. the deducer tries to deduce another properties form it (using deduction rules), and again and again.. until it reaches a conclusion that a sale should be offered on given product.
note that sometimes the deducer reaches multiple conclusion. In that case,  we peak one of them randomly (using Decider)

## Explainer feature - Please elaborate
After each sale is deduced, the module will log the sale that suggested, and explain why it suggested it. Meaning, what was the sequence of logical decisions made him decide to offer this sale. In this way the manager can monitor the module operation.