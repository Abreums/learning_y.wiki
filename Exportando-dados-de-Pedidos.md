"#% impex.setTargetFile( ""segmentacaofiscal.csv"" , true );"
INSERT_UPDATE SegmentacaoFiscal; pk[unique=true]; code ;description[lang=pt]
"#% impex.exportItemsFlexibleSearch(""SELECT {sf.pk}, {sf.code}, {sf.description[pt]} FROM {SegmentacaoFiscal AS sf}"");"


"#% impex.setTargetFile( ""order.csv"" , true );"

INSERT_UPDATE Order; pk[unique=true]; code ;creationtime; paymentmode(PaymentMode.code); paymentmode(PaymentMode.paymentcondition); paymentmode(PaymentMode.paymentform); paymentmode(PaymentMode.minimumordervalue); paymentmode(PaymentMode.salesorganization); totalprice; user(B2BCustomer.name); user(B2BCustomer.uid); site(BaseSite.uid); purchaseordernumber; totalpricewithst; shipmentdate(ShipmentDate.salesregion); shipmentdate(ShipmentDate.salesorganization); shipmentdate(ShipmentDate.shipdate); shipmentdate(ShipmentDate.shipdatelimit); totalst; erpordernumber; creditlimit; user(B2BCustomer.defaultb2bunit(B2BUnit.commercialActivityArea)); user(B2BCustomer.defaultb2bunit(B2BUnit.salesregion)); user(B2BCustomer.defaultb2bunit(B2BUnit.salesteam));fromemployeemodule

"#% impex.exportItemsFlexibleSearch(""SELECT {ord.pk}, {ord.code}, {pm.code}, {pm.paymentcondition},{pm.paymentform},{pm.minimumordervalue}, {pm.salesorganization}, {ord.totalprice}, {bbc.name}, {bbc.uid}, {ord.site}, {ord.purchaseordernumber}, {ord.totalpricewithst}, {sd.salesregion},{sd.salesorganization}, {sd.shipdate}, {sd.shipdatelimit}, {ord.totalst}, {ord.erpordernumber}, {ord.creditlimit}, {bbu.commercialActivityArea}, {bbu.salesregion}, {bbu.salesteam}, {ord.fromemployeemodule} FROM {Order AS ord JOIN BaseSite AS bs ON {ord.site}={bs.pk} JOIN PaymentMode AS pm ON {ord.paymentmode}={pm.pk} JOIN ShipmentDate AS sd ON {ord.shipmentdate} = {sd.pk} JOIN B2BCustomer AS bbc ON {ord.user}={bbc.pk} JOIN B2BUnit as bbu ON {bbc.defaultb2bunit}={bbu.pk}} WHERE {ord.creationtime} BETWEEN '2019-01-01' AND '2019-12-31 23:59:59'"");"



