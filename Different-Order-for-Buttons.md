Different order enum for boom-buttons.

### Order Enum
Use the following code to choose 3 different kinds of order for boom-buttons when they are booming or re-booming.
```
bmb.setOrderEnum(OrderEnum.DEFAULT);
bmb.setOrderEnum(OrderEnum.REVERSE);
bmb.setOrderEnum(OrderEnum.RANDOM);
```
Or in .xml:
```       
app:bmb_orderEnum="orderDefault"        
app:bmb_orderEnum="orderReverse"       
app:bmb_orderEnum="orderRandom"
```