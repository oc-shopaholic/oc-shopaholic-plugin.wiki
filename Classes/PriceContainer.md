# PriceContainer class

Available fields
  * (string) **price** - formatted price string (**"64,50"**)
  * (float) **price_value** - float price value (**64.5**)
  * (string) **old_price** - formatted price string, without discounts (**"70,50"**)
  * (float) **old_price_value** - float price value, without discounts (**70.5**)
  * (string) **discount_price** - formatted discount price string (**"6,00"**)
  * (float) **discount_price_value** - float discount price value (**6**)
  * (string) **price_per_unit** - formatted price per unit string (**"21,50"**)
  * (float) **price_per_unit_value** - float price per unit value (**21.5**)
  * (array|PriceContainerLog[]) **log** - array with price change log

# PriceContainerLog class

Available fields
  * (string) **price** - formatted price string (**"64,50"**)
  * (float) **price_value** - float price value (**64.5**)
  * (string) **old_price** - formatted price string, without discounts (**"70,50"**)
  * (float) **old_price_value** - float price value, without discounts (**70.5**)
  * (string) **discount_price** - formatted discount price string (**"6,00"**)
  * (float) **discount_price_value** - float discount price value (**6**)
  * (InterfacePromoMechanism) **mechanism** - PromoMechanism object with discount logic