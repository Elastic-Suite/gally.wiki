## Managing E-Commerce Content

Gally is **tailored for E-Commerce** and is able to deal out-of-the-box with the most commonly used concepts in the E-Commerce world : **products** and **categories**.

### Define your catalogs

In Gally, a **Catalog** is the representation of a _scope_ of your E-Commerce website.

If you're a retailer that is running several brands, like www.shoes-shop.com and www.glasses-shop.com, you'll want to create two different catalogs : 

- Shoes Shop
- Glasses Shop

### Define your localized catalogs

In Gally, a **Localized Catalog** is the combination of a **Catalog** and a **locale**. Under the hood, this will allow to have one Elasticsearch index per catalog and locale, to be able to deal with different languages.

So if your previously seen Shoes Shop and Glasses Shop are available both in english and french, you'll have two localized catalogs for each of them.

The resulting structure will then be : 

- Shoes Shop (Catalog) : 
  - Shoes Shop french (Localized Catalog)
  - Shoes Shop english (Localized Catalog)
- Glasses Shop (Catalog) : 
  - Glasses Shop french (Localized Catalog)
  - Glasses Shop english (Localized Catalog)

That's as simple as that. 

### Define your source fields and their options

Now that you have your catalogs and localized catalogs, it's time to teach Gally how your catalog structure looks like.

That's where **source fields** appears. In Gally, each **source field** is the representation of a _field_ of your entities.

Eg : If your products do have a name, a price and a brand, you need to tell Gally that you have those 3 source fields for the product entity type.

This step will help Gally to define properly the underlying __mapping__ of the Elasticsearch indices that will be used for indexing and searching in content.

The good news is, you don't have to bother with Elasticsearch complicated field types or to understand how they work, Gally's logic is wrapping this inside a more comprehensible manner to define field types.

#### Default source field types

| Type          | Details                                       | Example                                                         |
|---------------|-----------------------------------------------|-----------------------------------------------------------------|
| text          | Text fields                                   | Product Name, description, etc...                               | 
| keyword       | Non-analyzed text fields                      | String identifiers, etc...                                      | 
| select        | Fields that contains a closed list of values  | Brand, color, etc...                                            | 
| int           | Integer fields                                | Unique identifiers, numerical values etc...                     | 
| boolean       | True/false fields                             | "Eco label", "Suitable for childrens", etc...                   | 
| float         | Floating numbers                              | Not "price" (see below), but rather "width", "length", etc...   | 
| object        | Complex objects containing several sub-fields | Structured content (tree, persons with name and surname, etc...)|                                     
| date          | Date field                                    |                                                                 | 

#### Advanced source field types

| Type          | Details                             | Example                                                                    |
|---------------|-------------------------------------|----------------------------------------------------------------------------|
| price         | Price field                         | Product prices for different customer groups, including potential discount | 
| stock         | Stock field                         | Product stock field, including stock status and quantity                   |
| category      | Category/Product relation field     | Contains the list of categories a product belongs to                       | 
| reference     | Unique identifier field             | SKU                                                                        | 
| image         | Image field                         | URLs of the product images                                                 | 


### Sync your catalog data

### Using the API to search for products

## Managing additional content

But Gally is more clever than just products and categories. You can also add any other content type (pages, blog posts, etc...) to the engine easily, and to be able to search on those contents.

### Create Metadata

### Index content

### Search for additional content

