
# Carrier Input 2

Carrier information for the invoiced shipment. At least one of `mcNumber` or `dotNumber` must be provided.

## Class Name

`CarrierInput2`

## Cases

| Type |
|  --- |
| [`CarrierInput`](../../../doc/models/carrier-input.md) |
| [`CarrierInput1`](../../../doc/models/carrier-input-1.md) |

## CarrierInput

### Initialization Code

#### Example

```ts
const value: CarrierInput2 = {
  mcNumber: 'MC-654321',
  carrierName: 'Swift Logistics LLC',
  dotNumber: '7654321',
  scac: 'SWFT',
};
```

## CarrierInput1

### Initialization Code

#### Example

```ts
const value: CarrierInput2 = {
  dotNumber: '7654321',
  carrierName: 'Swift Logistics LLC',
  mcNumber: 'MC-654321',
  scac: 'SWFT',
};
```

