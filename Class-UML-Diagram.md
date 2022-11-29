![What2Keep Class Diagram drawio](https://user-images.githubusercontent.com/57431775/204424915-e8c7b176-6206-4062-baf9-aadc67826c8e.svg)

> Above: What2Keep Class Diagram

### User
Users are what each person using that app is, they have a unique Id, as well as an email and password which they use to login to the app. Users contain their list of categories which in turn contain their list of 

### Category
Categories are what individuals items are aggregated into, these are defined and managed by the user. Examples could be: jackets, Christmas decorations, shoes, cleaning supplies, etc. Each category contains any number of items in it. 

### Items
Items are the individual things that a user inputs into the app to keep track of. Information like an info description, and image, and a location can be used to help the user remember what the item is used for / where it is stored.
> The distinction between a category and a location is that a category for example can be 'jackets' but a location can describe where each individual jacket is stored. 

Every item belongs to a category.