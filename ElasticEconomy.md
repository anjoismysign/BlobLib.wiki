# ElasticEconomy Documentation

ElasticEconomy is a flexible economy system that supports both single-currency and multi-currency implementations through Vault's Economy system.

## Getting Started

To access ElasticEconomy, use the BlobLibEconomyAPI:

```java
ElasticEconomy economy = BlobLibEconomyAPI.getInstance().getElasticEconomy();
```

## Economy Types

ElasticEconomy can operate in three modes:

1. **Single Economy** (`isSingleEconomy()`) - Traditional single-currency economy
2. **Multi Economy** (`isMultiEconomy()`) - Multiple currency support
3. **Absent** (`isAbsent()`) - No economy provider available

## Usage Examples

### Check Economy Type
```java
ElasticEconomy economy = BlobLibEconomyAPI.getInstance().getElasticEconomy();

if (economy.isMultiEconomy()) {
    // Handle multi-currency operations
} else if (economy.isSingleEconomy()) {
    // Handle single-currency operations
} else {
    // Handle no economy provider case
}
```

### Working with Currencies
```java
// Get default currency
IdentityEconomy defaultCurrency = economy.getDefault();

// Get specific currency implementation
IdentityEconomy customCurrency = economy.getImplementation("gems");

// Check if currency exists
boolean hasCurrency = economy.existsImplementation("coins");

// Get all available currencies
Collection<IdentityEconomy> allCurrencies = economy.getAllImplementations();
```

### Working with Optional Implementations
```java
// Map an optional currency name to its implementation, falling back to default
Optional<String> currencyName = Optional.of("gems");
IdentityEconomy currency = economy.map(currencyName);
```

## Best Practices

1. Always check if the economy is absent before operations:
```java
if (economy.isAbsent()) {
    // Handle no economy provider case
    return;
}
```

2. Use the appropriate methods based on economy type:
```java
if (economy.isMultiEconomy()) {
    // Use specific implementations
    economy.getImplementation("custom_currency");
} else {
    // Use default implementation
    economy.getDefault();
}
```

3. Use the mapping function for optional currency names:
```java
economy.map(Optional.ofNullable(currencyName));
```
