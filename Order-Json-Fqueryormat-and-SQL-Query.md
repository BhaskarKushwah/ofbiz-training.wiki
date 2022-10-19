
***
{[
orderId: 00001

orderName: sample order

orderTypeId : SALES_ORDER

orderDate : 2021-10-25 09:00:00

statusId :ORDER_APPROVED

currencyUom :USD

productStoreId :9999

originFacilityId :Facility1

remainingSubTotal :900

grandtotal :1000
}]

{[
orderId : 00001

orderitemseqId : 00011

productId :00111

itemdescription : mobile

quantity : 1

unitamount  :1000

]}


1 insert into orderHeader (orderId ,orderName, orderTypeId, orderDate ,statusId, currencyUom, originFacilityId, productStoreId, remainingSubTotal, grandTotal) valus ('1', 'sample order','SALES_ORDER', '20222-10-18 09:30:00', , '2021-10-25 09:00:00', 'ORDER_APPROVED', 'USD', 'Facility1', '9999', '900', '1000');



2 insert into order_item(orderId,orderitemseqId,productId,quantity,uniamount) 
values('00001','00011','00111','mobile',' 1','1','1000');

