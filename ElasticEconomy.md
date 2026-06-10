# ElasticEconomy

ElasticEconomy is BlobLib's unified economy access. Your code talks to one interface and works unchanged whether the server has **no economy**, **one currency** (a classic Vault `Economy`), or **many currencies** (a `MultiEconomy` provider). BlobLib detects whichever is installed — no wiring needed.

## Getting it

```java
ElasticEconomy economy = BlobLibAPI.getInstance().getEconomyAPI().getElasticEconomy();
```

## The everyday case: pay and charge players

You almost always want the **default** currency. This works on every setup:

```java
ElasticEconomy economy = BlobLibAPI.getInstance().getEconomyAPI().getElasticEconomy();
if (!economy.isAbsent()) {
    IdentityEconomy currency = economy.getDefault();

    currency.deposit(player.getUniqueId(), 100.0);

    if (currency.has(player.getUniqueId(), 50.0)) {
        EconomyResponse response = currency.withdraw(player.getUniqueId(), 50.0);
        if (response.transactionSuccess()) {
            // charged!
        }
    }
}
```

`isAbsent()` is `true` only when no Vault-compatible economy plugin is installed at all.

## Multiple currencies

If a multi-currency provider is installed, you can address currencies by name:

```java
if (economy.isMultiEconomy()) {
    IdentityEconomy gems = economy.getImplementation("gems");
    gems.deposit(player.getUniqueId(), 10.0);
}
```

A handy pattern — let server owners pick the currency in your config, falling back to the default when unset:

```java
IdentityEconomy currency = economy.map(Optional.ofNullable(configCurrencyName));
```

On single-currency servers all of this still works: every lookup just returns the one wrapped economy, so you never need two code paths.

## Watch out for capability flags

Not every provider supports offline or UUID-based operations. Check before relying on them:

```java
if (currency.supportsUUIDOperations()) {
    double balance = currency.getBalance(uuid);
}
```

## Full reference

All states, `IdentityEconomy` methods (banks, accounts, per-world balances), and lifecycle details: [docs/bloblib-api/economy-api.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/bloblib-api/economy-api.md).
