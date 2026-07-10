## Gally data structure

In Gally, you define `Metadata` to describe the structure of the entities you send to Gally. Each `Metadata` contains multiple `SourceFields` that represent the properties your entities can have (such as their name, description, etc.).

All your entities are grouped into a `Catalog`, which includes as many `Localized Catalogs` as there are locales you want to manage.

Once your structure is defined, you can create one `Index` per `Metadata` and per `Localized Catalog`, and send your entities as `Documents` to these `Indexes`.

```mermaid
erDiagram
    Metadata ||--|{ SourceField : "has"
    Catalog ||--|{ LocalizedCatalog : "contains"
    LocalizedCatalog ||--|| Index : "defines settings"
    Metadata ||--|| Index : "defines mapping"
    Index ||--o{ Document : "stores"
```

## Authentication

First of all, all the *write* operations will require you to be authenticated.

You should have created an admin user during the setup of your project, that's the account you can use to operate with the API.

To authenticate your API calls, you have to use the **authentication_token** API :

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/authentication_token</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>{
  "email": "admin@example.com",
  "password": "apassword"
}</pre></td></tr> 
<tr><td>Response</td><td>The auth token</td></tr>
</table>
</details>

<details><summary>GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td>
<td><pre>
mutation {
  tokenAuthentication(input: {
    email: "admin@example.com"
    password: "apassword"
  }) {
    authentication { token }
  }
}
</pre></td></tr>
<tr>
<td>Response</td>
<td><pre>
{
  "data": {
    "tokenAuthentication": {
      "authentication": {
        "token": "eyJ0eXAi...o3w"
      }
    }
  }
}
</pre></td>
</tr>
</table>
</details>

This auth token has then to be injected as a **Bearer AUTH_TOKEN** in the `Authorization` HTTP header in all your subsequent API calls.

## Managing E-Commerce Content

Gally is **tailored for E-Commerce** and is able to deal out-of-the-box with the most commonly used concepts in the E-Commerce world : **products** and **categories**.

### Define your catalogs

In Gally, a **Catalog** is the representation of a _scope_ of your E-Commerce website.

If you're a retailer that is running several brands, like www.shiny-shoes-shop.com and www.classic-glasses-shop.com, you'll want to create two different catalogs :

- Shiny Shoes Shop
- Classic Glasses Shop

To create your catalog(s), you have to use the Catalog API. The catalog creation is required only once (or if later, you add a new catalog to your webshop).

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/catalogs</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "code": "shiny_shoes_com",
  "name": "Shiny Shoes Shop"
}
</pre></td></tr>
<tr><td>Response</td><td>The created catalog, with IRI (field `@id`) for later use
<pre>
{
  "@context": "/api/contexts/Catalog",
  "@id": "/api/catalogs/1",
  "@type": "Catalog",
  "id": 1,
  "code": "shiny_shoes_com",
  "name": "Shiny Shoes Shop",
  "localizedCatalogs": []
}
</pre>
</td></tr>
</table>
</details>

<details><summary>GraphQl</summary>

<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td>
<td><pre>
mutation {
  createCatalog(input: {
    code: "shiny_shoes_com"
    name: "Shiny Shoes Shop"
  }) {
    catalog {
      id
      _id
      code
      name
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>Here, the created catalog, with both :
- the IRI (field `id`) for later use in REST and GraphQL endpoints
- the internal ID (field `_id`)
<pre>
{
  "data": {
    "createCatalog": {
      "catalog": {
        "id": "/api/catalogs/1",
        "_id": 1,
        "code": "shiny_shoes_com"
        "name": "Shiny Shoes Shop"
      }
    }
  }
}
</pre>
</td></tr>
</table>
</details>

### Define your localized catalogs

In Gally, a **Localized Catalog** is the combination of a **Catalog** and a **locale**. Under the hood, this will allow to have one Elasticsearch index per catalog and locale, to be able to deal with different languages.

So if your previously seen Shiny Shoes Shop and Classic Glasses Shop are available both in English and French, you'll have two localized catalogs for each of them.

The resulting structure will then be :

- Shiny Shoes Shop (Catalog) :
  - Shiny Shoes French (Localized Catalog)
  - Shiny Shoes English (Localized Catalog)
- Classic Glasses Shop (Catalog) :
  - Classic Glasses French (Localized Catalog)
  - Classic Glasses English (Localized Catalog)

To create your localized catalog(s), you have to use the LocalizedCatalog API. The localized catalog(s) creation is required only once (or if later, you add a new locale to your webshop).

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/localizedcatalogs</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "name": "Shiny Shoes French",
  "code": "shiny_shoes_com_fr",
  "locale": "fr_FR",
  "currency": "EUR",
  "isDefault": true,
  "catalog": "/catalogs/1"
}
</pre></td></tr>
<tr><td>Response</td><td>The created localized catalog, with IRI (field `@id`) for later use
<pre>
{
  "@context": "/api/contexts/LocalizedCatalog",
  "@id": "/api/localized_catalogs/1",
  "@type": "LocalizedCatalog",
  "id": 1,
  "name": "Shiny Shoes French",
  "code": "shiny_shoes_com_fr",
  "locale": "fr_FR",
  "currency": "EUR",
  "isDefault": true,
  "catalog": "/api/catalogs/1",
  "localName": "French (France)"
}
</pre></td></tr>
</table>
</details>

<details><summary>GraphQl</summary>

<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
mutation {
  createLocalizedCatalog(input: {
    name: "Shiny Shoes French"
    code: "shiny_shoes_com_fr"
    locale: "fr_FR"
    currency: "EUR"
    isDefault: true
    catalog: "/api/catalogs/1"
  }) {
    localizedCatalog {
      id
      _id
      code
      name
    }
  }
}
</pre></td></tr>
<tr><td>Response</td><td>The created localized catalog, with IRI (field `id`) for later use
<pre>
{
  "data": {
    "createLocalizedCatalog": {
      "localizedCatalog": {
        "id": "/api/localized_catalogs/1",
        "_id": 1,
        "code": "shiny_shoes_com_fr",
        "name": "Shiny Shoes French"
      }
    }
  }
}
</pre></td></tr>
</table>
</details>

That's as simple as that.

### Define your source fields and their options

Now that you have your catalogs and localized catalogs, it's time to teach Gally how your catalog structure looks like.

That's where **source fields** appears. In Gally, each **source field** is the representation of a _field_ of your entities.

Eg : If your products do have a name, a price and a brand, you need to tell Gally that you have those 3 source fields for the product entity type.

This step will help Gally to define properly the underlying __mapping__ of the Elasticsearch indices that will be used for indexing and searching in content.

The good news is, you don't have to bother with Elasticsearch complicated field types or to understand how they work, Gally's logic is wrapping this inside a more comprehensible manner to define field types.

#### Default source field types

| Type          | Details                                       | Example                                                          |
|---------------|-----------------------------------------------|------------------------------------------------------------------|
| text          | Text fields                                   | Product Name, description, etc...                                | 
| keyword       | Non-analyzed text fields                      | String identifiers, etc...                                       | 
| select        | Fields that contains a closed list of values  | Brand, color, etc...                                             | 
| int           | Integer fields                                | Unique identifiers, numerical values etc...                      | 
| boolean       | True/false fields                             | "Eco label", "Suitable for children", etc...                     | 
| float         | Floating numbers                              | Not "price" (see below), but rather "width", "length", etc...    | 
| object        | Complex objects containing several sub-fields | Structured content (tree, persons with name and surname, etc...) |                                     
| date          | Date field                                    |                                                                  | 

#### Advanced source field types

| Type          | Details                             | Example                                                                    |
|---------------|-------------------------------------|----------------------------------------------------------------------------|
| price         | Price field                         | Product prices for different customer groups, including potential discount | 
| stock         | Stock field                         | Product stock field, including stock status and quantity                   |
| category      | Category/Product relation field     | Contains the list of categories a product belongs to                       | 
| reference     | Unique identifier field             | SKU                                                                        | 
| image         | Image field                         | URLs of the product images                                                 | 

#### Create source fields

First, you have to create all your source fields. Source fields creation is required only once, or if the data type of your source field has changed in your ECommerce application.

To create source fields, you have to use the SourceFields API :

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/sourcefields</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "code": "name",
  "defaultLabel": "Product Name",
  "type": "text",
  "isFilterable": true,   // Not mandatory
  "isSearchable": true,   // Not mandatory
  "isSortable": true,     // Not mandatory
  "isUsedForRules": true, // Not mandatory
  "weight": 1,            // Not mandatory
  "isSpellchecked": true, // Not mandatory
  "metadata": "/api/metadata/1"
}
</pre></td></tr>
<tr><td>Response</td><td>The created source field, with IRI for later use</td></tr>
</table>
</details>
<details><summary>REST Bulk</summary>
<table>
<tr><td>URL</td><td>/api/sourcefields/bulk</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
[
  {
    "metadata": "/api/metadata/1",
    "code": "brand",
    "type": "text",
    "defaultLabel": "Brand",
    "labels": [
      {
        "localizedCatalog": "/api/localized_catalogs/1",
        "label": "Marque"
      },
      {
        "localizedCatalog": "/api/localized_catalogs/7",
        "label": "Marca"
      }
    ],
    "isFilterable": true,   // Not mandatory
    "isSearchable": true,   // Not mandatory
    "isSortable": true,     // Not mandatory
    "isUsedForRules": true, // Not mandatory
    "weight": 1,            // Not mandatory
    "isSpellchecked": true  // Not mandatory
  },
  {
    "metadata": "/api/metadata/1",
    "code": "color",
    "type": "select",
    "defaultLabel": "Color",
    "labels": [
      {
        "localizedCatalog": "/api/localized_catalogs/1",
        "label": "Couleur"
      },
      {
        "localizedCatalog": "/api/localized_catalogs/7",
        "label": "Color"
      }
    ],
    "isFilterable": true,   // Not mandatory
    "isSearchable": true,   // Not mandatory
    "isSortable": true,     // Not mandatory
    "isUsedForRules": true, // Not mandatory
    "weight": 1,            // Not mandatory
    "isSpellchecked": true  // Not mandatory
  }
]
</pre></td></tr>
<tr><td>Response</td><td>The created source fields, with IRI for later use</td></tr>
</table>
</details>
<details><summary>GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
mutation {
  createSourceField(input: {
    code: "alternative_name",
    defaultLabel: "Product Alternative Name",
    type: "text",
    isSystem: false,
    isFilterable: true,   # Not mandatory
    isSearchable: true,   # Not mandatory
    isSortable: true,     # Not mandatory
    isUsedForRules: true, # Not mandatory
    weight: 1,            # Not mandatory
    isSpellchecked: true, # Not mandatory
    metadata: "/api/metadata/1"
  }) {
    sourceField {
      id
      _id
      code
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The created source field , with IRI (field `id`) for later use
<pre>
{
  "data": {
    "createSourceField": {
      "sourceField": {
        "id": "/api/source_fields/1",
        "_id": 1,
        "code": "name"
      }
    }
  }
}
</pre></td>
</tr>
</table>

</details>

Here are the details of all the source fields parameters :

| Parameter Name    | Detail                                                                                                         |
|-------------------|----------------------------------------------------------------------------------------------------------------|
| code*             | The code of the source field. Unique identifier.                                                               |
| defaultLabel*     | The label of the source field. Untranslated.                                                                   |
| type*             | The type of the source field. As explained before.                                                             |
| metadata*         | The entity type this fields relates to ("product", "category", or something else.                              |
| isFilterable      | If this field is used for filtering. Can be changed in the back-office later.                                  |
| isSearchable      | If this field is used for searching. Can be changed in the back-office later.                                  |
| isSortable        | If this field is used for sorting. Can be changed in the back-office later.                                    |
| isUsedForRules    | If this field is used for rules (virtual categories, boosts, etc...). Can be changed in the back-office later. |
| weight            | Weight of this field for searching. Can be changed in the back-office later.                                   |
| isSpellchecked    | If this field is spellchecked. Can be changed in the back-office later                                         |

#### Create source fields labels (when using several locales)

If you are having several locales (e.g. fr_FR and en_US), you'll have to tell Gally how a source field label should be translated for a given catalog. 
> If you use the bulk api to create sourceField, you can add labels in same api call, see previous section

Eg : "Material" should be "Matière" when browsing a French localized catalog.

You have to do so with the SourceFieldLabel API.

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/source_field_labels</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "sourceField": "/api/source_fields/4",          // The IRI of the "material" source field
  "localizedCatalog": "/api/localized_catalogs/1", // The localized catalog to target
  "label": "Matière"                          // The translated label
}
</pre></td></tr>
<tr><td>Response</td>
<td>The created source field label, with IRI (field `@id`) for later use
<pre>
{
  "@context": "/contexts/SourceFieldLabel",
  "@id": "/api/source_field_labels/137",
  "@type": "SourceFieldLabel",
  "id": 137,
  "sourceField": "/api/source_fields/4",
  "localizedCatalog": "/api/localized_catalogs/1",
  "label": "Matière"
}
</pre>
</td></tr>
</table>
</details>
<details><summary>GraphQl</summary>

<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
mutation {
  createSourceFieldLabel(input: {
    sourceField: "/api/source_fields/4",
    localizedCatalog: "/api/localized_catalogs/1",
    label: "Matière"
  }) {
    sourceFieldLabel {
      id
      _id
      label
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The created source field , with IRI (field `id`) for later use
<pre>
{
  "data": {
    "createSourceFieldLabel": {
      "sourceFieldLabel": {
        "id": "/source_field_labels/137",
        "_id": 137,
        "label": "Matière"
      }
    }
  }
}
</pre></td></tr>
</table>

</details>

#### Create source fields options (for "select" source fields)

For your source fields that are of type "select", it means they are option-based. You then need to inform Gally what are the options of each field.

Eg : "Material" could have the following options : "Cotton", "Wool", "Leather"...

You have to do so with the SourceFieldOption API.

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/source_field_options</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "code": "material_leather",         // Unique identifier of the option
  "sourceField": "/api/source_fields/4",  // The IRI of the "material" source field
  "position": 0,                      // The position of this option within all the options
  "defaultLabel": "Leather"           // The default label of this option
}
</pre></td></tr>
<tr><td>Response</td>
<td>The created option, with IRI (field `@id`) for later use
<pre>
{
  "@context": "/api/contexts/SourceFieldOption",
  "@id": "/api/source_field_options/1231",
  "@type": "SourceFieldOption",
  "id": 1231,
  "code": "material_leather",
  "sourceField": "/api/source_fields/4",
  "position": 0,
  "defaultLabel": "Leather",
  "labels": []
}
</pre>
</td></tr>
</table>
</details>
<details><summary>REST bulk</summary>
<table>
<tr><td>URL</td><td>/api/source_field_options/bulk</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
[
  {
    "sourceField": "/api/source_fields/1",
    "code": "brand_A",
    "defaultLabel": "Brand A",
    "labels": [
      {
        "localizedCatalog": "/api/localized_catalogs/1",
        "label": "Marque A"
      },
      {
        "localizedCatalog": "/api/localized_catalogs/7",
        "label": "Marca A"
      }
    ]
  },
  {
    "sourceField": "/api/source_fields/1",
    "code": "brand_B",
    "defaultLabel": "Brand B",
    "labels": [
      {
        "localizedCatalog": "/api/localized_catalogs/1",
        "label": "Marque B"
      },
      {
        "localizedCatalog": "/api/localized_catalogs/7",
        "label": "Marca B"
      }
    ]
  }
]
</pre></td></tr>
<tr><td>Response</td>
<td>The created options, with IRI (field `@id`) for later use
</td></tr>
</table>
</details>
<details><summary>GraphQl</summary>

<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
mutation {
  createSourceFieldOption(input: {
    code: "material_leather",         # Unique identifier of the option
    sourceField: "/api/source_fields/4",  # The IRI of the "material" source field
    position: 0,                      # The position of this option within all the options
    defaultLabel: "Leather"           # The default label of this option
  }) {
    sourceFieldOption {
      id
      code
      position
      defaultLabel
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The created source field , with IRI (field `id`) for later use
<pre>
{
  "data": {
    "createSourceFieldOption": {
      "sourceFieldOption": {
        "id": "/source_field_options/1231",
        "_id": 1231,
        "code": "material_leather",
        "position": 0,
        "defaultLabel": "Leather"
      }
    }
  }
}
</pre></td></tr>
</table>

</details>

#### Create source fields options labels (for "select" source fields, when using several locales)

If you are having several locales (e.g. fr_FR and en_US), you'll have to tell Gally how a source field option label should be translated for a given catalog.
> If you use the bulk api to create sourceField option, you can add labels in same api call, see previous section

Eg : "Leather" value of the "Material" Source Field should be "Cuir" when browsing a French localized catalog.

You have to do so with the SourceFieldOptionLabel API.

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/source_field_options_labels</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "sourceFieldOption": "/api/source_field_options/1231",  // IRI of the option created previously
  "localizedCatalog": "/api/localized_catalogs/1",        // IRI of the localized catalog the option belongs to
  "label": "Cuir"                                     // The translated label
}
</pre></td></tr>
<tr><td>Response</td><td>The created option label, with IRI (field `@id`) for later use
<pre>
{
  "@context": "api//contexts/SourceFieldOptionLabel",
  "@id": "/api/source_field_option_labels/1365",
  "@type": "SourceFieldOptionLabel",
  "id": 1365,
  "sourceFieldOption": {
    "@id": "/api/source_field_options/1231",
    "@type": "SourceFieldOption",
    "code": "material_leather"
  },
  "localizedCatalog": "/api/localized_catalogs/1",
  "label": "Cuir"
}
</pre></td></tr>
</table>
</details>

<details><summary>GraphQl</summary>

<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
mutation {
  createSourceFieldOptionLabel(input: {
    sourceFieldOption: "/api/source_field_options/1231",
    localizedCatalog: "/api/localized_catalogs/1",
    label: "Cuir"
  }) {
    sourceFieldOptionLabel {
      _id
      id
      label
      sourceFieldOption {
        id
        code
      }
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The created source field , with IRI (field `id`) for later use
<pre>
{
  "data": {
    "createSourceFieldOptionLabel": {
      "sourceFieldOptionLabel": {
        "_id": 1371,
        "id": "/api/source_field_option_labels/1371",
        "label": "Cuir",
        "sourceFieldOption": {
          "id": "/api/source_field_options/1231",
          "code": "material_leather"
        }
      }
    }
  }
}
</pre></td></tr>
</table>

</details>

### Sync your catalog data

Once your catalogs, localized catalogs, and source fields have been defined, you can send your data to Gally to get them indexed into Elasticsearch.

You will have to do this for **at least 2 entity types : "product" and "category"**. That's the minimum requirement to have a functional back-office in Gally.

#### Index your products

##### Create the index

You first have to ask for creating a new index by providing an existing entity type (product) and a localized catalog identifier (either the localized catalog code or its internal ID - **not** the IRI).

<details><summary>REST</summary>
<table>
<tr><td>URL</td><td>/api/indices</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "entityType": "product",
  "localizedCatalog": "shiny_shoes_com_fr"  // the localized catalog code (e.g. "shiny_shoes_com_fr" or id e.g. "1")
}
</pre></td></tr>
<tr><td>Response</td>
<td>The created index with IRI (field `@id`) and name (`name`) for later use
<pre>
{
  "@context": "/api/contexts/Index",
  "@id": "/api/indices/gally_shiny_shoes_com_fr_product_20230123_150312",
  "@type": "Index",
  "name": "gally_shiny_shoes_com_fr_product_20230123_150312",
  "aliases": [
    ".catalog_1",
    ".entity_product"
  ]
}
</pre>
</td></tr>
</table>
</details>

<details><summary>GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
mutation {
  createIndex(input: {
    entityType: "product"                   # existing metadata entity type
    localizedCatalog: "shiny_shoes_com_fr"  # the localized catalog code (e.g. "shiny_shoes_com_fr" or id e.g. "1")
  }) {
    index {
      id
      name
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The created index with IRI (field `id`) and name (`name`) for later use
<pre>
{
  "data": {
    "createIndex": {
      "index": {
        "id": "/api/indices/gally_shiny_shoes_com_fr_product_20230123_150605",
        "name": "gally_shiny_shoes_com_fr_product_20230123_150605",
        "aliases": [
          ".catalog_1",
          ".entity_product"
        ]
      }
    }
  }
}
</pre></td></tr>
</table>

</details>

This method will give you the newly created index identifier.

##### Bulk data in the index

Then, bulk your data into this newly created index :

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/index_documents</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "indexName": "string",
  "documents": [
    "[stringified version of the document json]",
    "[stringified version of the document json]",
    "[stringified version of the document json]",
    ...
  ]
}
</pre></td></tr>
</table>
</details>

The bulk Api is intended to be used with batches of items. You'll probably be willing to call it in a loop that is parsing your whole catalog and call it as much time as needed.

##### Bulk format

The Bulk API accepts jsonified version of the data you want to index. Your data has to be accurate with your source field types. The required data for a product document are : 
- Id 
- Sku
- Name
- Category
- Price
- Stock

Here is an example table of how your data should be structured per each type :

<table>
<th>Source Field Type</th><th>Data</th>
<tr><td>text</td><td><pre>name:"Nike red Shoes"</pre></td></tr>
<tr><td>keyword</td><td><pre>my_identifier:"075d8b8"</pre></td></tr>
<tr><td>select</td><td><pre>"fashion_size": [
    {
        "value": 33,
        "label": "XL"
    }, {
        "value": 37,
        "label": "XS"
    }, {
        "value": 36,
        "label": "S"
    }, {
        "value": 35,
        "label": "M"
    }, {
        "value": 34,
        "label": "L"
    }
]</pre></td></tr>
<tr><td>int</td><td><pre>"width":12</pre></td></tr>
<tr><td>boolean</td><td><pre>"has_video": {
        "value": true,
        "label": "Has Video"
    },</pre></td></tr>
<tr><td>float</td><td><pre>"length":127.04</pre></td></tr>
<tr><td>object</td><td><pre>"actor": {
        "firstname": "Hugh",
        "lastname": "Jackman"
    },</pre></td></tr>
<tr><td>date</td><td><pre>"created_at": "2022-09-07 14:57:19"</pre></td></tr>
<tr><td>price</td><td><pre>"price": [
    {
        "price": 88,
        "original_price": 88,
        "group_id": 0,
        "is_discounted": false
    }, {
        "price": 75,
        "original_price": 88,
        "group_id": 1,
        "is_discounted": true
    }, {
        "price": 88,
        "original_price": 88,
        "group_id": 2,
        "is_discounted": false
    }
],</pre></td></tr>
<tr><td>stock</td><td><pre>"stock": {
    "qty": 0,
    "status": true
},</pre></td></tr>
<tr><td>category</td><td><pre>"category": [
    {
        "category_uid": "Mg==",
        "id": "cat_2"
    }, {
        "name": "Tops",
        "category_uid": "OA==",
        "id": "cat_8"
    }, {
        "is_parent": true,
        "name": "Blouses & Shirts",
        "category_uid": "OQ==",
        "id": "cat_9"
    }
]</pre></td></tr>
<tr><td>reference</td><td><pre>"sku": "VT04"</pre></td></tr>
<tr><td>image</td><td><pre>"image": "\/v\/t\/vt04-mt_main.jpg"</pre></td></tr>
</table>


<details><summary>Example of a full product document</summary>

```json
{
	"entity_id": "1104",
	"attribute_set_id": "11",
	"type_id": "configurable",
	"sku": "VT04",
	"has_options": false,
	"required_options": false,
	"created_at": "2022-09-07 14:57:19",
	"updated_at": "2022-09-07 14:57:19",
	"visibility": {
		"value": "4",
		"label": "Catalog, Search"
	},
	"price": [{
		"price": 88,
		"original_price": 88,
		"group_id": 0,
		"is_discounted": false
	}, {
		"price": 88,
		"original_price": 88,
		"group_id": 1,
		"is_discounted": false
	}, {
		"price": 88,
		"original_price": 88,
		"group_id": 2,
		"is_discounted": false
	}, {
		"price": 88,
		"original_price": 88,
		"group_id": 3,
		"is_discounted": false
	}],
	"indexed_attributes": ["price", "name", "url_key", "description", "fashion_material", "fashion_style", "status", "tax_class_id", "fashion_color", "fashion_size", "has_video"],
	"category": [{
		"is_virtual": "false",
		"category_uid": "Mg==",
		"id": "cat_2"
	}, {
		"is_virtual": "false",
		"name": "Tops",
		"category_uid": "OA==",
		"id": "cat_8"
	}, {
		"is_parent": true,
		"is_virtual": "false",
		"name": "Blouses & Shirts",
		"category_uid": "OQ==",
		"id": "cat_9"
	}],
	"name": ["Anna Draped Top"],
	"url_key": ["anna-draped-top"],
	"description": ["<p>The Anna Draped Top hangs beautifully in the all the right places. The soft, sheer material offers graceful lines and seamless movement. Back lace detail and tie at the neckline complete the look.  <\/p><p>Features:<\/p><ul><li>Draped neckline<\/li><li>Capped sleeves<\/li><li>Hits at the hips<\/li><li>Lace detail back &amp; tie neckline<\/li><li>Hand wash, line dry<\/li><\/ul>"],
	"fashion_material": [{
		"value": "47",
		"label": "Cotton"
	}, {
		"value": "56",
		"label": "Viscose"
	}],
	"fashion_style": [{
		"value": "62",
		"label": "Short Sleeve"
	}, {
		"value": "72",
		"label": "Crew"
	}],
	"status": [{
		"value": 1,
		"label": "Enabled"
	}],
	"tax_class_id": [{
		"value": 2,
		"label": "Taxable Goods"
	}],
	"fashion_color": [{
		"value": 5,
		"label": "Gold"
	}, {
		"value": 25,
		"label": "Rain"
	}, {
		"value": 26,
		"label": "Mint"
	}, {
		"value": 24,
		"label": "Lilac"
	}, {
		"value": 28,
		"label": "Latte"
	}],
	"fashion_size": [{
		"value": 33,
		"label": "XL"
	}, {
		"value": 37,
		"label": "XS"
	}, {
		"value": 36,
		"label": "S"
	}, {
		"value": 35,
		"label": "M"
	}, {
		"value": 34,
		"label": "L"
	}],
	"has_video": [{
		"value": true,
		"label": "Has Video"
	}],
	"children_ids": [144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159],
	"children_attributes": ["indexed_attributes", "url_key", "description", "fashion_material", "fashion_style", "fashion_color", "fashion_size", "has_video"],
	"configurable_attributes": ["fashion_color", "fashion_size"],
	"children.indexed_attributes": ["name", "url_key", "description", "fashion_material", "fashion_style", "status", "tax_class_id", "fashion_color", "fashion_size", "has_video"],
	"children.url_key": ["anna-draped-top"],
	"children.description": ["<p>The Anna Draped Top hangs beautifully in the all the right places. The soft, sheer material offers graceful lines and seamless movement. Back lace detail and tie at the neckline complete the look.  <\/p><p>Features:<\/p><ul><li>Draped neckline<\/li><li>Capped sleeves<\/li><li>Hits at the hips<\/li><li>Lace detail back &amp; tie neckline<\/li><li>Hand wash, line dry<\/li><\/ul>"],
	"children.sku": ["VT04-RN-XS", "VT04-RN-S", "VT04-RN-M", "VT04-RN-L", "VT04-MT-XS", "VT04-MT-S", "VT04-MT-M", "VT04-MT-L", "VT04-LL-XS", "VT04-LL-S", "VT04-LL-M", "VT04-LL-L", "VT04-LA-XS", "VT04-LA-S", "VT04-LA-M", "VT04-LA-L"],
	"id": 1104,
	"stock": {
		"qty": 0,
		"status": true
	},
	"image": "\/v\/t\/vt04-mt_main.jpg"
}
```
</details>
<details><summary>Example of a bulk api call with two product documents</summary>
<table>
<tr><td>URL</td><td>/api/index_documents</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "indexName": "gally_shiny_shoes_com_fr_product_20230123_150605",
  "documents": [
    "{\"entity_id\":\"1104\",\"attribute_set_id\":\"11\",\"type_id\":\"configurable\",\"sku\":\"VT04\",\"has_options\":false,\"required_options\":false,\"created_at\":\"2022-09-07 14:57:19\",\"updated_at\":\"2022-09-07 14:57:19\",\"visibility\":{\"value\":\"4\",\"label\":\"Catalog, Search\"},\"price\":[{\"price\":88,\"original_price\":88,\"group_id\":0,\"is_discounted\":false},{\"price\":88,\"original_price\":88,\"group_id\":1,\"is_discounted\":false},{\"price\":88,\"original_price\":88,\"group_id\":2,\"is_discounted\":false},{\"price\":88,\"original_price\":88,\"group_id\":3,\"is_discounted\":false}],\"indexed_attributes\":[\"price\",\"name\",\"url_key\",\"description\",\"fashion_material\",\"fashion_style\",\"status\",\"tax_class_id\",\"fashion_color\",\"fashion_size\",\"has_video\"],\"category\":[{\"is_virtual\":\"false\",\"category_uid\":\"Mg==\",\"id\":\"cat_2\"},{\"is_virtual\":\"false\",\"name\":\"Tops\",\"category_uid\":\"OA==\",\"id\":\"cat_8\"},{\"is_parent\":true,\"is_virtual\":\"false\",\"name\":\"Blouses & Shirts\",\"category_uid\":\"OQ==\",\"id\":\"cat_9\"}],\"name\":[\"Anna Draped Top\"],\"url_key\":[\"anna-draped-top\"],\"description\":[\"<p>The Anna Draped Top hangs beautifully in the all the right places. The soft, sheer material offers graceful lines and seamless movement. Back lace detail and tie at the neckline complete the look.  </p><p>Features:</p><ul><li>Draped neckline</li><li>Capped sleeves</li><li>Hits at the hips</li><li>Lace detail back &amp; tie neckline</li><li>Hand wash, line dry</li></ul>\"],\"fashion_material\":[{\"value\":\"47\",\"label\":\"Cotton\"},{\"value\":\"56\",\"label\":\"Viscose\"}],\"fashion_style\":[{\"value\":\"62\",\"label\":\"Short Sleeve\"},{\"value\":\"72\",\"label\":\"Crew\"}],\"status\":[{\"value\":1,\"label\":\"Enabled\"}],\"tax_class_id\":[{\"value\":2,\"label\":\"Taxable Goods\"}],\"fashion_color\":[{\"value\":5,\"label\":\"Gold\"},{\"value\":25,\"label\":\"Rain\"},{\"value\":26,\"label\":\"Mint\"},{\"value\":24,\"label\":\"Lilac\"},{\"value\":28,\"label\":\"Latte\"}],\"fashion_size\":[{\"value\":33,\"label\":\"XL\"},{\"value\":37,\"label\":\"XS\"},{\"value\":36,\"label\":\"S\"},{\"value\":35,\"label\":\"M\"},{\"value\":34,\"label\":\"L\"}],\"has_video\":[{\"value\":true,\"label\":\"Has Video\"}],\"children_ids\":[144,145,146,147,148,149,150,151,152,153,154,155,156,157,158,159],\"children_attributes\":[\"indexed_attributes\",\"url_key\",\"description\",\"fashion_material\",\"fashion_style\",\"fashion_color\",\"fashion_size\",\"has_video\"],\"configurable_attributes\":[\"fashion_color\",\"fashion_size\"],\"children.indexed_attributes\":[\"name\",\"url_key\",\"description\",\"fashion_material\",\"fashion_style\",\"status\",\"tax_class_id\",\"fashion_color\",\"fashion_size\",\"has_video\"],\"children.url_key\":[\"anna-draped-top\"],\"children.description\":[\"<p>The Anna Draped Top hangs beautifully in the all the right places. The soft, sheer material offers graceful lines and seamless movement. Back lace detail and tie at the neckline complete the look.  </p><p>Features:</p><ul><li>Draped neckline</li><li>Capped sleeves</li><li>Hits at the hips</li><li>Lace detail back &amp; tie neckline</li><li>Hand wash, line dry</li></ul>\"],\"children.sku\":[\"VT04-RN-XS\",\"VT04-RN-S\",\"VT04-RN-M\",\"VT04-RN-L\",\"VT04-MT-XS\",\"VT04-MT-S\",\"VT04-MT-M\",\"VT04-MT-L\",\"VT04-LL-XS\",\"VT04-LL-S\",\"VT04-LL-M\",\"VT04-LL-L\",\"VT04-LA-XS\",\"VT04-LA-S\",\"VT04-LA-M\",\"VT04-LA-L\"],\"id\":1104,\"stock\":{\"qty\":0,\"status\":true},\"image\":\"/v/t/vt04-mt_main.jpg\",\"date_of_manufacture\":\"2021-06-30\",\"manufacture_location\":\"43.607413, 3.871533\"}",
    "{\"entity_id\":\"1105\",\"attribute_set_id\":\"11\",\"type_id\":\"configurable\",\"sku\":\"VT03\",\"has_options\":false,\"required_options\":false,\"created_at\":\"2022-09-07 14:57:19\",\"updated_at\":\"2022-09-07 14:57:19\",\"visibility\":{\"value\":\"4\",\"label\":\"Catalog, Search\"},\"price\":[{\"price\":98,\"original_price\":98,\"group_id\":0,\"is_discounted\":false},{\"price\":98,\"original_price\":98,\"group_id\":1,\"is_discounted\":false},{\"price\":98,\"original_price\":98,\"group_id\":2,\"is_discounted\":false},{\"price\":98,\"original_price\":98,\"group_id\":3,\"is_discounted\":false}],\"cost\":23.31,\"indexed_attributes\":[\"price\",\"name\",\"url_key\",\"description\",\"fashion_material\",\"fashion_style\",\"status\",\"tax_class_id\",\"fashion_color\",\"fashion_size\",\"has_video\"],\"category\":[{\"is_virtual\":\"false\",\"category_uid\":\"Mg==\",\"id\":\"cat_2\"},{\"is_virtual\":\"false\",\"name\":\"Tops\",\"category_uid\":\"OA==\",\"id\":\"cat_8\"},{\"is_parent\":true,\"is_virtual\":\"false\",\"name\":\"Blouses & Shirts\",\"category_uid\":\"OQ==\",\"id\":\"cat_9\"}],\"name\":[\"Susanna Draped Tank\"],\"url_key\":[\"susanna-draped-tank\"],\"description\":[\"<p>The Susana Draped Tank is made of heathered jersey material and flaunts a draped, wrapover front. This sleeveless top doesn't sacrifice comfort for style. Yes, you can have it all. </p><p>Features:</p><ul><li>V-neck</li><li>Sleeveless</li><li>Hits at the waist</li><li>Wrapover front</li><li>Machine wash, line dry</li></ul>\"],\"fashion_material\":[{\"value\":\"47\",\"label\":\"Cotton\"},{\"value\":\"55\",\"label\":\"Spandex\"}],\"fashion_style\":[{\"value\":\"63\",\"label\":\"Sleeveless\"},{\"value\":\"75\",\"label\":\"V-neck\"}],\"status\":[{\"value\":1,\"label\":\"Enabled\"}],\"tax_class_id\":[{\"value\":2,\"label\":\"Taxable Goods\"}],\"fashion_color\":[{\"value\":5,\"label\":\"Gold\"},{\"value\":25,\"label\":\"Rain\"},{\"value\":26,\"label\":\"Mint\"},{\"value\":27,\"label\":\"Lily\"},{\"value\":24,\"label\":\"Lilac\"}],\"fashion_size\":[{\"value\":33,\"label\":\"XL\"},{\"value\":37,\"label\":\"XS\"},{\"value\":36,\"label\":\"S\"},{\"value\":35,\"label\":\"M\"},{\"value\":34,\"label\":\"L\"}],\"has_video\":[],\"children_ids\":[160,161,162,163,164,165,166,167,168,169,170,171,172,173,174,175],\"children_attributes\":[\"indexed_attributes\",\"url_key\",\"description\",\"fashion_material\",\"fashion_style\",\"fashion_color\",\"fashion_size\",\"has_video\"],\"configurable_attributes\":[\"fashion_color\",\"fashion_size\"],\"children.indexed_attributes\":[\"name\",\"url_key\",\"description\",\"fashion_material\",\"fashion_style\",\"status\",\"tax_class_id\",\"fashion_color\",\"fashion_size\",\"has_video\"],\"children.url_key\":[\"susanna-draped-tank\"],\"children.description\":[\"<p>The Susana Draped Tank is made of heathered jersey material and flaunts a draped, wrapover front. This sleeveless top doesn't sacrifice comfort for style. Yes, you can have it all. </p><p>Features:</p><ul><li>V-neck</li><li>Sleeveless</li><li>Hits at the waist</li><li>Wrapover front</li><li>Machine wash, line dry</li></ul>\"],\"children.sku\":[\"VT03-RN-XS\",\"VT03-RN-S\",\"VT03-RN-M\",\"VT03-RN-L\",\"VT03-MT-XS\",\"VT03-MT-S\",\"VT03-MT-M\",\"VT03-MT-L\",\"VT03-LY-XS\",\"VT03-LY-S\",\"VT03-LY-M\",\"VT03-LY-L\",\"VT03-LL-XS\",\"VT03-LL-S\",\"VT03-LL-M\",\"VT03-LL-L\"],\"id\":1105,\"stock\":{\"qty\":0,\"status\":true},\"image\":\"/v/t/vt03-rn_main.jpg\",\"date_of_manufacture\":\"2023-08-02\",\"manufacture_location\":\"47.2030827,-1.5532463\"}"
  ]
}
</pre></td></tr>
</table>
</details>

##### Install the index

When you are done with bulks, you can finish the installation of your index which will make sure that:
* from now on, this is the index that will be targeted when you use the API search endpoints for the given entity type and localized catalog ;
* this works because your index receives a special unique index alias of the form `[prefix]_[localized_catalog_code]_[entity_type]` which characterizes the *live* index for that localized catalog and entity type.


<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/indices/install/{name}
Example:<pre>/api/indices/install/gally_shiny_shoes_com_fr_product_20230123_150312</pre>
</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
<tr><td>Response</td>
<td>The installed index with updated aliases and status.<br />
Note the extra alias which is similar to the index name but without the timestamp.
<pre>
{
  "@context": "/contexts/Index",
  "@id": "/indices/gally_shiny_shoes_com_fr_product_20230123_150605",
  "@type": "Index",
  "name": "gally_shiny_shoes_com_fr_product_20230123_150605",
  "aliases": [
    ".catalog_1",
    ".entity_product"
  ],
  "docsCount": 0,
  "size": "226b",
  "entityType": "product",
  "localizedCatalog": "/localized_catalogs/1",
  "status": "indexing"
}
</pre>
</td></tr>
</table>
</details>

<details><summary>GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
mutation {
  installIndex(input: {
    name: "gally_shiny_shoes_com_fr_product_20230123_150605"
  }) {
    index {
      name
      aliases
      status
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The installed index with updated aliases and status.<br />
Note the extra alias which is similar to the index name but without the timestamp.
<pre>
{
  "data": {
    "installIndex": {
      "index": {
        "name": "gally_shiny_shoes_com_fr_product_20230123_150605",
        "aliases": [
          ".catalog_1",
          ".entity_product",
          "gally_shiny_shoes_com_fr_product"
        ],
        "status": "live"
      }
    }
  }
}
</pre></td></tr>
</table>
</details>

#### Index your categories

##### Create the index

As for product, you first have to ask for creating a new index by providing the entity type (category) and a localized catalog identifier (either the localized catalog code or its internal ID - **not** the IRI).

<details><summary>REST</summary>
<table>
<tr><td>URL</td><td>/api/indices</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>
{
  "entityType": "category",
  "localizedCatalog": "shiny_shoes_com_fr"  // the localized catalog code (e.g. "shiny_shoes_com_fr" or id e.g. "1")
}
</pre></td></tr>
<tr><td>Response</td>
<td>The created index with IRI (field `@id`) and name (`name`) for later use
<pre>
{
  "@context": "/contexts/Index",
  "@id": "/indices/gally_shiny_shoes_com_fr_category_20230123_150312",
  "@type": "Index",
  "name": "gally_shiny_shoes_com_fr_category_20230123_150312",
  "aliases": [
    ".catalog_1",
    ".entity_category"
  ]
}
</pre>
</td></tr>
</table>
</details>

<details><summary>GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
mutation {
  createIndex(input: {
    entityType: "product"                   # existing metadata entity type
    localizedCatalog: "shiny_shoes_com_fr"  # the localized catalog code (e.g. "shiny_shoes_com_fr" or id e.g. "1")
  }) {
    index {
      id
      name
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>The created index with IRI (field `id`) and name (`name`) for later use
<pre>
{
  "data": {
    "createIndex": {
      "index": {
        "id": "/indices/gally_shiny_shoes_com_fr_category_20230123_150605",
        "name": "gally_shiny_shoes_com_fr_category_20230123_150605",
        "aliases": [
          ".catalog_1",
          ".entity_category"
        ]
      }
    }
  }
}
</pre></td></tr>
</table>

</details>

This method will give you the newly created category index name.

##### Bulk data in the index

Then, bulk your data into this newly created index.

The required data for a category document are :
- id
- parent_id (can be null)
- name
- level
- path (ids of all parent categories separated by "/")

⚠️ For a given catalog, only **one** category may have a `null` (or missing) `parent_id` : the root category. Indexing more than one root category for the same catalog will make the index installation fail.

<details><summary>Example of a full category document</summary>

```json
{
  "id": "cat_4",
  "parent_id": "cat_3",
  "level": "3",
  "path": "cat_2\/cat_3\/cat_4",
  "name": [
    "Belts"
  ],
  "created_at": "2022-09-07 14:52:26",
  "updated_at": "2022-09-23 09:19:34",
  "position": "1",
  "children_count": "0",
  "is_active": true,
  "url_key": [
    "venia-belts"
  ],
  "url_path": [
    "venia-accessories\/venia-belts"
  ]
}
```
</details>

##### Install the index

When you are done with bulks, you can install the index as you've done for products.

#### Differential indexing

You may not want to re-create a new index and process all your content when something has changed by your side. That's where differential indexing will help you.

If you have some data that has changed recently (Eg : a product has been edited), here's how you want to proceed :

##### Get the current "live" index

You can get the current live index by calling the indices API :

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/index_documents</td></tr>
<tr><td>Method</td><td>GET</td></tr>
<tr><td>Response</td><td><pre>  "hydra:member": [
    {
      "@id": "/indices/gally_en_fr_product_20230112_152027",
      "@type": "Index",
      "name": "gally_en_fr_product_20230112_152027",
      "aliases": [
        ".catalog_11",
        ".entity_product",
        "gally_en_fr_product"
      ],
      "docsCount": 0,
      "size": "226b",
      "entityType": "product",
      "localizedCatalog": "/localized_catalogs/11",
      "status": "live"
    },
    {
      "@id": "/indices/gally_fr_fr_product_20230112_152026",
      "@type": "Index",
      "name": "gally_fr_fr_product_20230112_152026",
      "aliases": [
        ".catalog_9",
        ".entity_product",
        "gally_fr_fr_product"
      ],
      "docsCount": 1703,
      "size": "1mb",
      "entityType": "product",
      "localizedCatalog": "/localized_catalogs/9",
      "status": "live"
    },.... </pre></td></tr>
</table>
</details>

The index (or indices) that has **status:live** and **entityType:product** are the ones that you want to index your modified data into.

##### Bulk your updated data

Just call the bulk API to those indices with the updated data.

### Using the API to search for products

To search on products, you are supposed to use the **specialized GraphQl search api 'products()'**.
You can provide multiple arguments to precise your search :

| Query arguments   | Details                                                                                                                                                                                                    |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| requestType       | The identifier of the "request type" : in which context you are retrieving products. Could be `product_catalog` (catalog navigation) or `product_search` (fulltext search).                                |
| localizedCatalog  | The code or id of the localized catalog you're searching on.                                                                                                                                               |
| currentPage       | Current page                                                                                                                                                                                               |
| pageSize          | Page size                                                                                                                                                                                                  |
| currentCategoryId | Indicates the current Category you are browsing. Mandatory for `product_catalog` requests.                                                                                                                 |
| search            | The text query to use for fulltext searching. Mandatory for `product_search` requests.                                                                                                                     |
| sort              | The field that should be used for sorting, with the selected direction (`asc` or `desc`)                                                                                                                   |
| filter            | An array of filters to apply. The list of available filters is automatically generated according to the filterable source fields of the `product` metadata. You can find more details in the next section. |

This api can handle complexe filter with nested criteria. You can apply filter on a product field with this different operators:
- `eq`: The product field value match exactly the filter value
- `in`: The product field value is one of the filter values
- `match`:
- `exist`: If the filter value is true, the product field value should be defined. If the filter value is false, the product field value should not be defined.
- `gt` (`gte`) : The product field value is greater (or equal) to the filter value 
- `lt` (`lte`) : The product field value is lower (or equal) to the filter value 

The filter operator depends on the type of the associated source field:

| Source Field Type               | Filter type     | Available operator                               | Example                                                             |
|---------------------------------|-----------------|--------------------------------------------------|---------------------------------------------------------------------|
| text, keyword, reference, image | text            | `eq`, `in`, `match` and `exist`                  | `{ description: { match: "bags" } }`<br/>`{ sku: { eq: "mysku1" }}` |
| int, float, date                | numeric         | `eq`, `in`, `gt`, `gte`, `lt`, `lte` and `exist` | `{ cost: { lte: 120 }}`                                             |
| boolean                         | boolean         | `eq` and `exist`                                 | `{ is_active: { eq: true }}`                                        |
| select                          | select          | `eq`, `in` and `exist`                           | `{ brand_value: { exist: true }}`                                   |
| price                           | price           | `eq`, `in`, `gt`, `gte`, `lt`, `lte` and `exist` | `{ price__price: { gt: 50 }}`                                       |
| stock                           | stock           | `eq` and `exist`                                 | `{ stock__status: { eq: true }}`                                    |
| category                        | category        | `eq`                                             | `{ category__id: { eq: 1254 }}`                                     |
| object                          | Not managed yet |                                                  |                                                                     |

You can use multiple filters at once, the result will contain the products that match all the provided filters:
```graphql
filter: [
  { description: { match: "bags" } }
  { price__price: { gt: 50 }}
  { category__id: { eq: 1254 }}
]
```

If you want to create more complexe queries, you can use the `boolFilter`. This a special filter that can combine multiple filter with boolean logic. Its behavior is based on [elasticsearch boolean query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html). This filter has its own special operator:
- `_must`: Only the product matching the filters listed here will be in the result.
- `_should`: The product matching this filters here will have a better score.
- `_not`: The product matching the filters listed here will be excluded from the result.

<details>
  <summary>There is some examples</summary>

  - You want to list the blue products if their price is greater than 50€ but you want to exclude product from the category 10:
    ```
    filter: [
      {
        boolFilter: {
          _must: [
            { color__value: { eq: "blue" } }
            { price__price: { gt: 50.0 } }
          ]
          _not: [
            { category__id: { eq: 10 } }
          ]
        } 
      }
    ]
    ```
  - You want to list product that are in the category "Bags" (with the id 4) or which contains "Bags" in their name:
    ```
    filter: [
      {
        boolFilter: {
          _must: [
            { 
              boolFilter: {
                _should: [
                  { category__id: { eq: 4 } }
                  { name: { match: "Bags" } }
                ]
              }
            }
          ]
        } 
      }
    ]
    ```
</details>

There is the list of the data you can ask the products search api :

| Query fields                | Details                                                                                                                                                                                                               |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **collection**              | **The list of the products matching your search.**                                                                                                                                                                    |
| collection.*                | Source field of product to display in the response (eg: `id`, `name`, `price.price`).                                                                                                                                 |
| **paginationInfo**          | **Usefull data to build pagination toolbar**                                                                                                                                                                          |  
| paginationInfo.itemsPerPage | Maximum number of products in the current page.                                                                                                                                                                       |
| paginationInfo.lastPage     | Last page with products.                                                                                                                                                                                              |
| paginationInfo.totalCount   | Number of products matching your search.                                                                                                                                                                              |
| **sortInfo**                | **Information about the current sort used for the product in result**                                                                                                                                                 |
| sortInfo.current.field      | Current field used for sorting result.                                                                                                                                                                                |
| sortInfo.current.direction  | Current sort direction used in result.                                                                                                                                                                                |
| **aggregations**            | **List of aggregated data from the product in result**                                                                                                                                                                |
| aggregations.field          | Source field code.                                                                                                                                                                                                    |
| aggregations.label          | Source field label.                                                                                                                                                                                                   |
| aggregations.count          | Number of products having a value for this source field.                                                                                                                                                              |
| aggregations.type           | Type of the aggregation, can be `checkbox`, `slider`, `boolean` or `category`.                                                                                                                                        |
| aggregations.hasMore        | You can configure by source field a limit of the number of elements to display in the aggregation. The default value is '10'. The `hasMore` boolean indicate if the aggregation has more value than the one displayed |
| aggregations.options.label  | Label of the source field option.                                                                                                                                                                                     |
| aggregations.options.value  | Value of the source field option.                                                                                                                                                                                     |
| aggregations.options.count  | Number of products that match this source field option value.                                                                                                                                                         |

<details><summary>Example GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
query getProducts(
  $requestType: ProductRequestTypeEnum!,
  $localizedCatalog: String!,
  $currentPage: Int,
  $currentCategoryId: String,
  $pageSize: Int,
  $search: String,
  $sort: ProductSortInput
) {
  products(
    requestType: $requestType,
    localizedCatalog: $localizedCatalog,
    currentPage: $currentPage,
    currentCategoryId: $currentCategoryId,
    pageSize: $pageSize,
    search: $search,
    sort: $sort,
    filter: [
      {
        boolFilter: {
          _must: [
            { 
              boolFilter: {
                _should: [
                  { category__id: { eq: 4 } }
                  { name: { match: "Bags" } }
                ]
              }
            }
          ]
        } 
      }
    ]
  ) {
    collection {
      ...on Product {
        id 
        sku 
        name 
        score 
        image 
        stock { status }
        price { price }
      }
    }
    paginationInfo { lastPage itemsPerPage totalCount }
    sortInfo {
      current { field direction }
    }
    aggregations {
      field 
      label 
      type 
      options { count label value }
      hasMore
    }
  }
}
</pre></td></tr>
<tr><td>Variables</td>
<td><pre>
{
  "localizedCatalog": "1",
  "requestType": "product_search",
  "currentPage": 1,
  "pageSize": 10,
  "search": "scarf"
}
</pre></td></tr>
</table>
</details>

## Managing additional content

But Gally is more clever than just products and categories. You can also add any other content type (pages, blog posts, etc...) to the engine easily, and to be able to search on those contents.

### Create Metadata

To index additional content (pages, articles, blog posts, recipes, etc...) you need to create "metadata" associated to each of them.

<details><summary>REST</summary>

<table>
<tr><td>URL</td><td>/api/metadata</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td><pre>{
  "entity": "blog_post"
}</pre></td></tr> 
<tr><td>Response</td><td>The created metadata, with IRI for later use</td></tr>
</table>
</details>

<details><summary>GraphQl</summary>

<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td>
<td><pre>
mutation {
  createMetadata(input: {
    entity: "blog_post"
  }) {
    metadata {
      id
      _id
      entity
    }
  }
}
</pre>
</td></tr>
<tr><td>Response</td><td>Here, the created metadata, with both :
- the IRI (field `id`) for later use in REST and GraphQL endpoints
- the internal ID (field `_id`)
<pre>
{
  "data": {
    "createMetadata": {
      "metadata": {
        "id": "/metadata/4",
        "_id": 4,
        "entity": "blog_post"
      }
    }
  }
}
</pre>
</td></tr>
</table>
</details>

### Init the source fields of your metadata

As you could do for Products or Categories, you will have to define the source fields of your custom content type.

[This is done the same way as for "product" or "category"](#define-your-source-fields-and-their-options)

:warning: For additional metadata, you have to create one field that is named **id** which has the **integer** type. This field is mandatory because it's used internally as an unique identifier.

### Index content

Once you're done with the data structure of your additional content types, you can proceed to index them.

You can refer to the [Sync your catalog data](#sync-your-catalog-data) : this is exactly the same, except that you have to do this for your additional entity types.

So repeat the steps for them : 

- create index
- bulk the data
- install the index

### Search for additional content

To search on additional content, you are supposed to use the **standardized GraphQl search api 'documents()'**.
You can provide multiple arguments to precise your search :

| Query arguments   | Details                                                                                                         |
|-------------------|-----------------------------------------------------------------------------------------------------------------|
| entityType        | The identifier of the metadata you're searching on.                                                             |
| localizedCatalog  | The code or id of the localized catalog you're searching on.                                                    |
| currentPage       | Current page                                                                                                    |
| pageSize          | Page size                                                                                                       |
| search            | The text query to use for searching. Mandatory for fulltext requests.                                           |
| filter            | A combination of filters on source fields that are filterables. You can find more details in the next section.  |
| sort              | The field that should be used for sorting, with the selected direction (`asc` or `desc`)                        |

This api can handle complexe filter with nested criteria. This is the different types of filter you can use:

| Filter type | Available operator            | Example                                                   |
|-------------|-------------------------------|-----------------------------------------------------------|
| existFilter | None                          | `{ existFilter: { field: "description"}}`                 |
| equalFilter | `eq` and `in`                 | `{ equalFilter: { field: "sku", eq: "mysku1" }}`          |
| matchFilter | `match`                       | `{ matchFilter: { field: "description", match: "bags" }}` |
| rangeFilter | `gt`, `gte`, `lt` and `lte`   | `{ rangeFilter: { field: "cost", lte: 120 }}`             |
| boolFilter  | `_must`, `_should` and `_not` | See next section.                                         |

You can use multiple filters at once, the result will contain the documents that match all the provided filters:
```graphql
filter: [
  { equalFilter: { field: "sku", eq: "mysku1" }}
  { matchFilter: { field: "description", match: "bags" }}
  { rangeFilter: { field: "cost", lte: 120 }}
]
```

If you want to create more complexe queries, you can use the `boolFilter`. This a special filter that can combine multiple filter with boolean logic. Its behavior is based on [elasticsearch boolean query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html). This filter has its own special operator:
- `_must`: Only the documents matching the filters listed here will be in the result.
- `_should`: The documents matching this filters here will have a better score.
- `_not`: The documents matching the filters listed here will be excluded from the result.

<details>
  <summary>There is some examples</summary>

- You want to list the documents of color blue if their price is greater than 50€, but you want to exclude documents from the category 10:
  ```
  filter: [
    {
      boolFilter: {
        _must: [
          { equalFilter: { field: "color__value", eq: "blue" }}
          { rangeFilter: { field: "price__price", gt: "50.0" }}
        ]
        _not: [
          { equalFilter: { field: "category__id", eq: "10" }}
        ]
      } 
    }
  ]
  ```
- You want to list documents that are in the category "Bags" (with the id 4) or which contains "Bags" in their title:
  ```
  filter: [
    {
      boolFilter: {
        _must: [
          { 
            boolFilter: {
              _should: [
                { equalFilter: { field: "category__id", eq: "4" }}
                { equalFilter: { field: "title", eq: "Bags" }}
              ]
            }
          }
        ]
      } 
    }
  ]
  ```
</details>

There is the list of the data you can ask the documents search api :

| Query fields                | Details                                                                                                                                                                      |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **collection**              | **The list of the documents matching your search.**                                                                                                                          |
| collection.id               | Document id.                                                                                                                                                                 |
| collection.data             | Document data (all source field values indexed in the elasticsearch document).                                                                                               |
| collection.index            | Name of the index where the document come from.                                                                                                                              |
| collection.score            | Score of the document for this query.                                                                                                                                        |
| collection.source           | Document raw data as they were indexed in elasticsearch.                                                                                                                     |
| **paginationInfo**          | **Usefull data to build pagination toolbar**                                                                                                                                 |  
| paginationInfo.itemsPerPage | Maximum number of documents in the current page.                                                                                                                             |
| paginationInfo.lastPage     | Last page with documents.                                                                                                                                                    |
| paginationInfo.totalCount   | Number of documents matching your search.                                                                                                                                    |
| **sortInfo**                | **Information about the current sort used for the documents in result**                                                                                                      |
| sortInfo.current.field      | Current field used for sorting result.                                                                                                                                       |
| sortInfo.current.direction  | Current sort direction used in result.                                                                                                                                       |
| **aggregations**            | **List of aggregated data from the documents in result**                                                                                                                     |
| aggregations.field          | Source field code.                                                                                                                                                           |
| aggregations.label          | Source field label.                                                                                                                                                          |
| aggregations.count          | Number of documents having a value for this source field.                                                                                                                    |
| aggregations.type           | Type of the aggregation, can be `checkbox`, `slider`, `boolean` or `category`.                                                                                               |
| aggregations.hasMore        | The limit of the number of elements to display in the aggregation is 10 by default. The `hasMore` boolean indicate if the aggregation has more value than the one displayed. |
| aggregations.options.label  | Label of the source field option.                                                                                                                                            |
| aggregations.options.value  | Value of the source field option.                                                                                                                                            |
| aggregations.options.count  | Number of documents that match this source field option value.                                                                                                               |

<details><summary>Example GraphQl</summary>
<table>
<tr><td>URL</td><td>/api/graphql</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Body</td><td>
<pre>
query getDocuments(
  $entityType: String!,
  $localizedCatalog: String!,
  $currentPage: Int,
  $pageSize: Int,
  $search: String,
  $sort: SortInput
) {
  documents(
    entityType: $entityType,
    localizedCatalog: $localizedCatalog,
    currentPage: $currentPage,
    pageSize: $pageSize,
    search: $search,
    sort: $sort,
    filter: [
      {
        boolFilter: {
          _must: [
            { equalFilter: { field: "color.value", eq: "blue" }}
            { rangeFilter: { field: "price.price", gt: "50.0" }}
          ]
          _not: [
            { equalFilter: { field: "category.id", eq: "10" }}
          ]
        } 
      }
    ]
  ) {
    collection {
      ...on Document { id data }
    }
    paginationInfo { lastPage itemsPerPage totalCount }
    sortInfo {
      current { field direction }
    }
    aggregations {
      field 
      label 
      type 
      options { count label value }
      hasMore
    }
  }
}
</pre></td></tr>
<tr><td>Variables</td>
<td><pre>
{
  "entityType": "product",
  "localizedCatalog": "1",
  "currentPage": 1,
  "pageSize": 10,
  "search": "scarf"
}
</pre></td></tr>
</table>
</details>

### Using the API to get autocomplete items
The autocomplete feature can be fully managed by the front, to get products the [**standardized GraphQl search api 'products()'**](#using-the-api-to-search-for-products) can be called and to get any other entity the [**standardized GraphQl search api 'documents()'**](#search-for-additional-content) can be called.

Find below an example to get products and categories in the same GraphQl query for the term 'Dress':

```graphql
query getAutoCompleteDocuments($requestType: ProductRequestTypeEnum!, $localizedCatalog: String!, $currentPage: Int, $currentCategoryId: String, $pageSize: Int, $search: String, $sort: ProductSortInput, $categoryEntityType: String!, $categoryLocalizedCatalog: String!, $categoryCurrentPage: Int, $categoryPageSize: Int, $categorySearch: String, $categorySort: SortInput) {
  products: products(
    requestType: $requestType
    localizedCatalog: $localizedCatalog
    currentPage: $currentPage
    currentCategoryId: $currentCategoryId
    pageSize: $pageSize
    search: $search
    sort: $sort
    filter: null
  ) {
    collection {
      ... on Product {
        id
        sku
        name
        score
        image
        stock {
          status
        }
        price {
          price
        }
      }
    }
    paginationInfo {
      lastPage
      itemsPerPage
      totalCount
    }
    sortInfo {
      current {
        field
        direction
      }
    }
  }
  categories: documents(
    entityType: $categoryEntityType
    localizedCatalog: $categoryLocalizedCatalog
    currentPage: $categoryCurrentPage
    pageSize: $categoryPageSize
    search: $categorySearch
    sort: $categorySort
    filter: null
  ) {
    collection {
      ... on Document {
        id
        score
        source
      }
    }
    paginationInfo {
      lastPage
      itemsPerPage
      totalCount
    }
    sortInfo {
      current {
        field
        direction
      }
    }
  }
}

variables = {
    "localizedCatalog": "com_en",
    "requestType": "product_search",
    "currentPage": 1,
    "pageSize": 5,
    "search": "Dress",
    "categoryEntityType": "category",
    "categoryLocalizedCatalog": "com_en",
    "categoryCurrentPage": 1,
    "categoryPageSize": 5,
    "categorySearch": "Dress"
}

```
