# External APIs

## Open food facts

Ist eine Datenbank die Fakten über Nahrungsmittel sammelt. Die Daten stammen von diversen Benutzern, die dies freiwillig erfassen.

**Schnittstellen Dokumentation.**
<https://openfoodfacts.github.io/api-documentation/#jump-2READrequests-Getnutritionfactsforaspecificbarcode>

```javascript
[GET]
'https://world.openfoodfacts.org/api/v2/product/04963406'
```

Die Antword wurde aus gekürtzt auf die benötigten Rückgabefelder. Eine komplette Antwort ist [hier](https://world.openfoodfacts.org/api/v2/product/04963406) zu finden.

```JSON
{
    "code": "04963406",
    "product": {
        "id": "04963406",
        "product_name": "Coca-Cola",
        "product_name_de": "Coca-Cola",
        "generic_name": "",
        "product_quantity": "360",
        "quantity": "12 fl oz (355 ml)",
        "nutrient_levels": {
            "fat": "low",
            "salt": "low",
            "saturated-fat": "low",
            "sugars": "high"
        },
        "nutriments": {
            "carbohydrates": 39,
            "carbohydrates_100g": 11,
            "carbohydrates_serving": 39,
            "carbohydrates_unit": "g",
            "carbohydrates_value": 39,
            "energy": 586,
            "energy-kcal": 140,
            "energy-kcal_100g": 39.4,
            "energy-kcal_serving": 140,
            "energy-kcal_unit": "kcal",
            "energy-kcal_value": 140,
            "energy_100g": 165,
            "energy_serving": 586,
            "energy_unit": "kcal",
            "energy_value": 140,
            "fat": 0,
            "fat_100g": 0,
            "fat_serving": 0,
            "fat_unit": "g",
            "fat_value": 0,
            "fiber": 0,
            "fiber_100g": 0,
            "fiber_serving": 0,
            "fiber_unit": "g",
            "fiber_value": 0,
            "proteins": 0,
            "proteins_100g": 0,
            "proteins_serving": 0,
            "proteins_unit": "g",
            "proteins_value": 0,
            "salt": 0.1125,
            "salt_100g": 0.0317,
            "salt_serving": 0.1125,
            "salt_unit": "mg",
            "salt_value": 112.5,
            "saturated-fat": 0,
            "saturated-fat_100g": 0,
            "saturated-fat_serving": 0,
            "saturated-fat_unit": "g",
            "saturated-fat_value": 0,
            "sodium": 0.045,
            "sodium_100g": 0.0127,
            "sodium_serving": 0.045,
            "sodium_unit": "mg",
            "sodium_value": 45,
            "sugars": 39,
            "sugars_100g": 11,
            "sugars_serving": 39,
            "sugars_unit": "g",
            "sugars_value": 39
        },
        "brands": "Coca Cola",
        "brands_tags": [
            "coca-cola"
        ],
        "nova_group": 4,
        "image_front_small_url": "https://images.openfoodfacts.org/images/products/04963406/front_en.21.200.jpg",
        "image_front_thumb_url": "https://images.openfoodfacts.org/images/products/04963406/front_en.21.100.jpg",
        "image_front_url": "https://images.openfoodfacts.org/images/products/04963406/front_en.21.400.jpg",
        "image_small_url": "https://images.openfoodfacts.org/images/products/04963406/front_en.21.200.jpg",
        "image_thumb_url": "https://images.openfoodfacts.org/images/products/04963406/front_en.21.100.jpg",
        "image_url": "https://images.openfoodfacts.org/images/products/04963406/front_en.21.400.jpg",
        "created_t": 1375384688,
        "last_modified_t": 1625479440,
    },
    "status": 1,
    "status_verbose": "product found"
}
```

## EAN-Search

**Schnittstellen Dokumentation.**
<https://www.ean-search.org/ean-api-intro.html>

```javascript
[GET]
'https://api.ean-search.org/api?token=abcdef&op=barcode-lookup&format=json&ean=5099750442227'
```

```JSON
[
  {
    "ean":"5099750442227",
    "name":"Michael Jackson, Thriller",
    "categoryId":"15",
    "categoryName":"Music",
    "issuingCountry":"UK"
  }
]
```
