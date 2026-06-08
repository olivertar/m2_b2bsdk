# Orangecat_B2BSDK

**Package:** `orangecat/module-b2bsdk-installer`

**Version:** 0.0.3

**License:** OSL-3.0

**Author:** Oliverio Gombert <olivertar@gmail.com>

**Website:** [orangecat.es/en/b2bsdk](https://orangecat.es/en/b2bsdk/)

---

## Table of Contents

1. [Overview](#overview)
2. [Included Modules](#included-modules)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Module Dependency Chain](#module-dependency-chain)

---

## Overview

`Orangecat_B2BSDK` is a **meta-installer package**. It contains no PHP code or Magento logic of its own. Its sole purpose is to declare all Orangecat B2B modules as composer dependencies, allowing the entire suite to be installed with a single composer command.

---

## Included Modules

| Package | Module | Description |
|---|---|---|
| `orangecat/module-company` | [`Orangecat_Company`](https://github.com/olivertar/m2_company) | Core B2B module — company entity, customer approval, registration |
| `orangecat/module-company-credit` | [`Orangecat_CompanyCredit`](https://github.com/olivertar/m2_companycredit) | Credit payment method per company |
| `orangecat/module-company-methods` | [`Orangecat_CompanyMethods`](https://github.com/olivertar/m2_companymethods) | Payment and shipping restrictions per company |
| `orangecat/module-company-sales-rep` | [`Orangecat_CompanySalesRep`](https://github.com/olivertar/m2_companysalesrep) | Assign admin users as sales representatives to companies |
| `orangecat/module-prices` | [`Orangecat_Prices`](https://github.com/olivertar/m2_prices) | Customer-specific product pricing |
| `orangecat/module-prices-company` | [`Orangecat_PricesCompany`](https://github.com/olivertar/m2_pricescompany) | Link price lists to companies |
| `orangecat/module-prices-list` | [`Orangecat_PricesList`](https://github.com/olivertar/m2_priceslist) | Price list management |
| `orangecat/module-product-lists` | [`Orangecat_ProductLists`](https://github.com/olivertar/m2_productlists) | Saved product lists / order templates for customers |
| `orangecat/module-purchase-order` | [`Orangecat_PurchaseOrder`](https://github.com/olivertar/m2_purchaseorder) | Purchase order approval workflow |
| `orangecat/module-quickorder` | [`Orangecat_QuickOrder`](https://github.com/olivertar/m2_quickorder) | Bulk add-to-cart by SKU |
| `orangecat/module-returns` | [`Orangecat_Returns`](https://github.com/olivertar/m2_returns) | RMA / return requests |
| `orangecat/module-visibility` | [`Orangecat_Visibility`](https://github.com/olivertar/m2_visibility) | Content and product visibility rules per customer group |

---

## Requirements

- Magento 2.4.x
- PHP >= 8.1
- All packages available on Packagist under the `orangecat` vendor

---

## Installation

### Via Composer

```bash
composer require orangecat/module-b2bsdk-installer
```

This pulls in all 12 modules listed above.

### Enable all modules

Run inside the PHP container:

```bash
bin/magento module:enable \
    Orangecat_Company \
    Orangecat_CompanyCredit \
    Orangecat_CompanyMethods \
    Orangecat_CompanySalesRep \
    Orangecat_Prices \
    Orangecat_PricesCompany \
    Orangecat_PricesList \
    Orangecat_ProductLists \
    Orangecat_PurchaseOrder \
    Orangecat_QuickOrder \
    Orangecat_Returns \
    Orangecat_Visibility

bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy -f
bin/magento cache:flush
```

## Module Dependency Chain

```
orangecat/core → https://github.com/olivertar/m2_core
  └── Orangecat_Company → https://github.com/olivertar/m2_company
        ├── Orangecat_Prices
        │     ├── Orangecat_PricesList
        │     └── Orangecat_PricesCompany
        ├── Orangecat_CompanyCredit
        ├── Orangecat_CompanyMethods
        ├── Orangecat_CompanySalesRep
        └── Orangecat_PurchaseOrder

Orangecat_ProductLists   (standalone)
Orangecat_QuickOrder     (standalone)
Orangecat_Returns        (standalone)
Orangecat_Visibility     (standalone)
```

`Orangecat_Company` must be installed and enabled before all modules that depend on it. Standalone modules have no inter-module dependency within the suite.
