## Payment Mode

"#% impex.setTargetFile( ""paymentmode.csv"" , true );"
insert_update PaymentMode; pk[unique=true]; active; code ; paymentcondition;paymentform;minimumordervalue;salesorganization
"#% impex.exportItemsFlexibleSearch(""SELECT {paym.pk}, {paym.active}, {paym.code}, {paym.paymentcondition},{paym.paymentform},{paym.minimumordervalue},{paym.salesorganization} FROM {PaymentMode AS paym}"");"

## Base Site

"#% impex.setTargetFile( ""basesite.csv"" , true );"
insert_update BaseSite; pk[unique=true]; uid
"#% impex.exportItemsFlexibleSearch(""SELECT {bs.pk}, {bs.uid} FROM {BaseSite AS bs}"");"

## Shipment Date

"#% impex.setTargetFile( ""shipmentdate.csv"" , true );"
insert_update ShipmentDate; pk[unique=true]; salesregion; salesorganization; shipdate; shipdatelimit
"#% impex.exportItemsFlexibleSearch(""select {s.pk}, {s.salesregion}, {s.salesorganization}, {s.shipdate}, {s.shipdatelimit} from {ShipmentDate AS s}"");"

## Order     
Atenção: Use intervalo para arquivos menores!

"#% impex.setTargetFile( ""order.csv"" , true );"
insert_update Order; pk[unique=true]; code ; creationtime; paymentmode; totalprice; user; site; purchaseordernumber; totalpricewithst; shipmentdate; totalst; erpordernumber; creditlimit
"#% impex.exportItemsFlexibleSearch(""SELECT {ord.pk}, {ord.code}, {ord.paymentmode}, {ord.totalprice}, {ord.user}, {ord.site}, {ord.purchaseordernumber}, {ord.totalpricewithst}, {ord.shipmentdate}, {ord.totalst}, {ord.erpordernumber}, {ord.creditlimit} FROM {Order AS ord} where {ord.creationtime} > '2019-12-20 10:10:00.0' AND {ord.creationtime} < '2019-12-31 24:00:00.0'"");"

