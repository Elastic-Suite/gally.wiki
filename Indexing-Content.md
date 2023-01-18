## Managing E-Commerce Content

Gally is **tailored for E-Commerce** and is able to deal out-of-the-box with the most commonly used concepts in the E-Commerce world : **products** and **categories**.

### Define your catalogs

In Gally, a **Catalog** is the representation of a _scope_ of your E-Commerce website.

If you're a retailer that is running several brands, like www.shoes-shop.com and www.glasses-shop.com, you'll want to create two different catalogs : 

- Shoes Shop
- Glasses Shop

### Create your localized catalogs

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

### Create your source fields and their options

### Sync your catalog data

### Using the API to search for products

## Managing additional content

But Gally is more clever than just products and categories. You can also add any other content type (pages, blog posts, etc...) to the engine easily, and to be able to search on those contents.

### Create Metadata

### Index content

### Search for additional content

