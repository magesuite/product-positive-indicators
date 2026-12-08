# MageSuite_ProductPositiveIndicators

## Overview

- Module: `MageSuite_ProductPositiveIndicators`
- Namespace: `MageSuite\ProductPositiveIndicators`
- Package: `creativestyle/magesuite-product-positive-indicators`
- GitLab repo: `magesuite/product-positive-indicators`
- Project: reusable MageSuite module
- Depends on (only `Magento_Catalog` is in `module.xml`):
  - `Magento_Catalog`: product/category attributes, attribute edit tabs, PDP blocks
  - `MageSuite_ProductTile` (not declared): `BadgeInterface`, `Block\Tile\Fragment`, the `product_tile` handle and `product.tile.container.badges`
  - `MageSuite_Frontend` (not declared): `BreadcrumbCategoryFinderInterface`, `SortingDestination` source model
  - `Smile_ElasticsuiteCatalog` (not declared): autocomplete plugin and `AttributeConfig` argument
  - `Magento_Swatches`, `Magento_InventorySalesApi`, `Magento_InventoryCatalog`, `Magento_Checkout`, `Magento_Shipping`, `Magento_ConfigurableProduct` (not declared)
- Admin config: MageSuite tab, section `positive_indicators` (groups `only_x_available`, `popular_icon`, `recently_bought`, `fast_shipping`, `expected_delivery`, `free_shipping`, `top_attributes`)
- ACL: `MageSuite_ProductPositiveIndicators::config_positive_indicators` (config), `MageSuite_ProductPositiveIndicators::order_queue_length_update` (REST)
- Config readers: `Helper/Configuration.php` (base, reads the whole group as a DataObject) and `Helper/Configuration/*.php` per indicator

## Summary

Adds "positive indicators" that push conversion on the storefront: low stock ("only X available"), popular badge, recently bought counter, fast shipping countdown, expected delivery date, free shipping note/badge, and a "Top Spec" badge for product attributes whose values beat a configured threshold. Popular, recently bought and top-attribute flags are precomputed by nightly crons (also available as CLI commands) and stored as product EAV attributes; the rest is calculated on render. Badges appear on the PDP, in product tiles and in the ElasticSuite search autocomplete.

## Features

### 1. Only X available (low stock)

- Entry: `Block/OnlyXAvailable/Product.php`, block `indicator.low-stock` in `product.info.form.content` (`view/frontend/layout/catalog_product_view.xml`)
- Config: `positive_indicators/only_x_available/is_enabled` (default `0`), `quantity` (`0`)
- DB: product and category attribute `qty_available`
- Logic:
  - threshold priority: product `qty_available` → current or breadcrumb category `qty_available` → config `quantity`
  - simple products only, manage stock on, backorders off; qty = salable qty of the current website stock (`Helper/Product::getProductQty()`)
  - shown when `0 < qty < threshold`

### 2. Popular icon (LED-2301, HAAR-3419)

- Entry: cron `indicator_popular_products` (`0 1 * * *`, `Cron/PopularIcon.php`), CLI `indicator:popularicon:refresh`; service `Model/PopularIconProducts.php`
- Display: PDP block `indicator.popular.badge` (`Block/PopularIcon/Product.php`), tile badge `product.tile.badge.positive_indicators.popular` (`Block/Tile/Fragment/Badge/Popular.php`, template `popularicon/tile-badge.phtml`), autocomplete plugin (feature 7)
- Config: `popular_icon/is_enabled` (`0`), `sort_by` (`price`), `sort_direction` (`desc`), `number_of_products` (`3`), `min_value` (no default; HAAR-3419)
- DB: product attributes `popular_icon`, `popular_icon_categories` (comma-separated category IDs), category attribute `popular_icon` (empty or `1` = category takes part)
- Logic:
  - clears both attributes on all flagged products, then for every active category of level > 1 takes the top N enabled, visible products by `sort_by` (anchor forced) and with `sort_by >= min_value`
  - tile badge is always rendered but on category listings (`.product-items`) it is visually hidden by the theme; `view/frontend/web/js/tile-badge-shower.js` (block in `default.xml`) adds class `visible` only when the current category is in `data-visible-in-categories`
- Gotchas:
  - `Cron/PopularIcon.php` hardcodes store ID 1 as current store; config is read in that store's scope
  - tile output is cached by the product tile, so visibility must stay a client-side decision; do not move the category check into PHP

### 3. Recently bought

- Entry: cron `indicator_recently_bought_products` (`0 1 * * *`), CLI `indicator:recentlybought:refresh`; `Model/RecentlyBoughtProducts.php`; PDP block `indicator.recently-bought`
- Config: `recently_bought/is_enabled` (`0`), `period` (days, `0`), `minimal` (`0`)
- DB: product attributes `recently_bought`, `recently_bought_sum`, overrides `recently_bought_period`, `recently_bought_minimal`
- Logic:
  - always clears flags first; nothing more when disabled or `period`/`minimal` is 0
  - counts `sales_order_item` rows (not qty) per product from `period` days ago until yesterday; flags products reaching `minimal`
- Gotchas:
  - one count query and two attribute updates per product of the whole catalog; slow on large catalogs

### 4. Fast shipping (MGS-5284, MIC-1110)

- Entry: `Block/FastShipping/Product.php`, block `indicator.fast-shipping`; calculation in `Service/DataProvider/FastShipping.php` (base `Service/DeliveryDataProvider.php`)
- REST: `GET /V1/webapi/fastshipping/orderqueuelength/:orderQueueLength` → `Service/OrderQueueLengthUpdater.php`, saves `order_queue_length` at default scope (0–8760, digits only) and flushes the config cache
- Config: `fast_shipping/is_enabled` (`0`), `working_days` (`1,2,3,4,5`, Sunday = `0`), `holidays` (`dd.mm.yyyy` per line), `delivery_today_time` (`16:00`), `working_hours` (`0`), `order_queue_length` (`0`, hours, default scope only)
- Logic:
  - `max_today_time` = cut-off minus queue length; on non-working days it is midnight
  - next shipping day: consumes `working_hours` per business day until the queue minus time left today is used up; returns nothing when `working_hours` is 0
  - `canDisplayFastShippingText()` is true for configurables, otherwise `isSaleable()` (MIC-1110)
- Gotchas:
  - `Helper/Configuration::convertSecondsToHours()` actually converts hours to seconds
  - the module template renders nothing useful; theme-creativeshop overrides it and the layout (variants today/tomorrow/other)

### 5. Expected delivery (TOYS-751)

- Entry: `Block/ExpectedDelivery/Product.php`, block `indicator.expected-delivery`; `Service/DataProvider/ExpectedDelivery.php`
- Config: `expected_delivery/is_enabled` (`0`), `default_shipping_time` (days), `working_days`, `holidays`, `delivery_today_time` (`16:00`)
- DB: product attributes `use_time_needed_to_ship_product`, `time_needed_to_ship_product`
- Logic:
  - only for salable products; shipping days from the product when `use_time_needed_to_ship_product` is set, else config; must be 1–365
  - plugin `Plugin/Catalog/Api/ProductRepositoryInterface/ValidateShippingTimeInDays.php` (`beforeSave`, global, no sortOrder) rejects non-integer or out-of-range values on product save
  - calendar loops are capped (`ABSOLUTE_MAX_CALENDAR_ITERATIONS`), so a config with no working days returns nothing instead of hanging

### 6. Free shipping (KRG-2688, P2G-2391, MGS-5306)

- Entry: `Service/FreeShipping.php` (preference for `FreeShippingInterface`); PDP blocks `indicator.free-shipping` and `indicator.free-shipping.badge`; tile badge `Block/Tile/Fragment/Badge/FreeShipping.php`
- Config: `free_shipping/free_shipping_method` (carrier code), `show_in_product_tiles`, `show_text_note_on_products_detailpage`, `show_badge_on_products_detailpage`, `show_in_search_autosuggest` (all `1`)
- Logic:
  - carrier = quote shipping method carrier when a quote is already in the session (no quote is initialised, MGS-5306), else the configured default method if it ships to `general/country/default`
  - threshold = `carriers/<code>/free_shipping_subtotal` (`freeshipping` carrier: active flag is `active`, others `free_shipping_enable`)
  - free when final price ≥ threshold; result memoised per product ID per request
- Gotchas:
  - `Helper/Product` and `MageSuite\ContentConstructorFrontend\Model\ProductCarousel\ProductIndicators` depend on this service

### 7. Search autocomplete indicators

- Entry: `Plugin/Smile/ElasticsuiteCatalog/Model/Autocomplete/Product/ItemFactory/AddIndicatorsToSearchFlyout.php` (`afterCreate`, global, sortOrder 10); `popular_icon` added to `AttributeConfig::additionalSelectedAttributes` in `etc/di.xml`
- Logic: sets `popular_icon` and `free_shipping` labels on the item; rendered by theme-creativeshop `Smile_ElasticsuiteCatalog/web/template/autocomplete/product.html`

### 8. Top attributes ("Top Spec" badge, MGS-5178)

- Entry (admin): tab "Manage Top Attribute" on product attribute edit (`Plugin/AddTopAttributeTab.php` `beforeAddTab` + `Block/Adminhtml/Product/Attribute/Edit/Tab/AddTopAttribute.php`, layout `catalog_product_attribute_edit.xml`); `Plugin/CalculateTopAttribute.php` (`beforeSave` on `Magento\Catalog\Model\ResourceModel\Eav\Attribute`, global)
- Entry (frontend): `Plugin/Catalog/Block/Product/View/Attributes/AddTopAttributeBadge.php` (`afterGetAdditionalData`, sortOrder 10) appends `Block/TopAttributes/Badge.php` HTML to matching values in the PDP attribute table
- Cron: `indicator_top_attribute_refresh` (`0 1 * * *`), CLI `indicator:topattribute:refresh`
- Config: `top_attributes/is_enabled` (`1`)
- DB: `catalog_eav_attribute.top_attribute_enabled`, `top_attribute_sign`, `top_attribute_value` (JSON per store ID), `top_attribute_min_value` (JSON per store ID) via legacy `Setup/UpgradeSchema.php`; extension attributes in `etc/extension_attributes.xml`
- Logic:
  - signs `>`, `>=`, `<`, `<=`, `=`, `[]` (one of comma list), `%` (top x %); `Parser/TopAttribute.php` compares the first number found in the value; multiselect values are split on `, `
  - for `%`: min value = `max - (max - min) * x / 100`; select/multiselect calculated on attribute save from option labels, text/textarea/price by the nightly cron from product values
- Gotchas:
  - `CalculateTopAttribute` serialises `top_attribute_value` on every attribute save, including saves from other code
  - the cron reads `entity_id` from the attribute backend table; on Adobe Commerce the column is `row_id`, the query fails and the exception is swallowed, so min values become empty

## Setup

- Product/category attributes come from legacy `Setup/UpgradeData.php` (version gates up to `1.0.5`, `setup_version` 1.0.5); `Setup/Patch/Data/RemoveStoreAttributeValues.php` deletes store-level values of the global indicator attributes

## Dead code

- `etc/frontend/routes.xml` registers front name `indicators`, but there is no `Controller/` directory
- `view/frontend/templates/fastshipping/ajax.phtml`: no layout or class references it
- `Service/DeliveryDataProviderInterface` preference points to `Service\DeliveryDataProvider`, which does not implement it (it has no `getDeliveryData()`); no caller injects the interface

## Known inaccuracies

- `etc/changelog.xml`: `<module id="MageSuite_ProductBestsellersRanking">` is the wrong module ID; entries cite both `LED-2301` and `LEDS-2301` (commit `f542c66` says `LED-231`) for the same popular badge work
- Module templates are minimal placeholders; theme-creativeshop overrides `expecteddelivery`, `fastshipping`, `freeshipping`, `onlyxavailable`, `popularicon/product-badge` and `recentlybought` templates. `fastshipping/product.phtml` here calls the protected `getDeliveryData()` from the template (resolves to a magic getter, returns `null`) and uses `json_decode()`
- Plugins `add_top_attribute_tabs_plugin`, `calculate_top_attribute_plugin`, `validate_shipping_time_in_days` have no `sortOrder`

## Tests

- Integration: `Test/Integration/` (only-X-available, popular icon and recently bought blocks and models, `Helper/Product`, expected delivery provider, free shipping service, shipping-time validation plugin)
- Unit: `Test/Unit/` (fast shipping block and provider, top attribute parser, order queue updater)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-product-positive-indicators/Test/` (run as in `mgs-cli`)
- Not covered: top attribute admin tab and cron, autocomplete plugin, tile badge JS
