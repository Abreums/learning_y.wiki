## Recupera descrições da segmentação fiscal (não estão vinculados aos pedidos por chave primária)

"#% impex.setTargetFile( ""segmentacaofiscal.csv"" , true );"
INSERT_UPDATE SegmentacaoFiscal; pk[unique=true]; code ;description[lang=pt]
"#% impex.exportItemsFlexibleSearch(""SELECT {sf.pk}, {sf.code}, {sf.description[pt]} FROM {SegmentacaoFiscal AS sf}"");"


## Recupera os pedidos


"#% impex.setTargetFile( ""order.csv"" , true );"

INSERT_UPDATE Order; pk[unique=true]; code ;creationtime; paymentmode(PaymentMode.code); paymentmode(PaymentMode.paymentcondition); paymentmode(PaymentMode.paymentform); paymentmode(PaymentMode.minimumordervalue); paymentmode(PaymentMode.salesorganization); totalprice; user(B2BCustomer.name); user(B2BCustomer.uid); site(BaseSite.uid); purchaseordernumber; totalpricewithst; shipmentdate(ShipmentDate.salesregion); shipmentdate(ShipmentDate.salesorganization); shipmentdate(ShipmentDate.shipdate); shipmentdate(ShipmentDate.shipdatelimit); totalst; erpordernumber; creditlimit; user(B2BCustomer.defaultb2bunit(B2BUnit.commercialActivityArea)); user(B2BCustomer.defaultb2bunit(B2BUnit.salesregion)); user(B2BCustomer.defaultb2bunit(B2BUnit.salesteam));fromemployeemodule

"#% impex.exportItemsFlexibleSearch(""SELECT {ord.pk}, {ord.code}, {pm.code}, {pm.paymentcondition},{pm.paymentform},{pm.minimumordervalue}, {pm.salesorganization}, {ord.totalprice}, {bbc.name}, {bbc.uid}, {ord.site}, {ord.purchaseordernumber}, {ord.totalpricewithst}, {sd.salesregion},{sd.salesorganization}, {sd.shipdate}, {sd.shipdatelimit}, {ord.totalst}, {ord.erpordernumber}, {ord.creditlimit}, {bbu.commercialActivityArea}, {bbu.salesregion}, {bbu.salesteam}, {ord.fromemployeemodule} FROM {Order AS ord JOIN BaseSite AS bs ON {ord.site}={bs.pk} JOIN PaymentMode AS pm ON {ord.paymentmode}={pm.pk} JOIN ShipmentDate AS sd ON {ord.shipmentdate} = {sd.pk} JOIN B2BCustomer AS bbc ON {ord.user}={bbc.pk} JOIN B2BUnit as bbu ON {bbc.defaultb2bunit}={bbu.pk}} WHERE {ord.creationtime} BETWEEN '2019-01-01' AND '2019-12-31 23:59:59'"");"



## Recupera os conteúdos das Entries dos pedidos

"#% impex.setTargetFile( ""orderentry.csv"" , true );"

INSERT_UPDATE OrderEntry; pk[unique=true]; order; order(Order.code); product(Product.code); product(Product.name[lang=pt]); product(Product.commercialName); quantity; desiredquantity; confirmedquantity; confirmedquantitysim; unit(Unit.code); baseprice;totalprice;tablepricekg;tablepricecx;tablepriceun;totalpricewithst; totaltableprice; totalentrynetweight; totalentrygrossweight; refusalreason; reasondescription; confirmedquantityinorder; totalentrydiscount; selectedsimilar; orderentrystatus(OfflineStatusEntry.Code); negotiatedpricevalues(NegotiatedPriceValues.percentvalue); negotiatedpricevalues(NegotiatedPriceValues.absolutevalue); negotiatedpricevalues(NegotiatedPriceValues.secondaryabsolutevalue)

"#% impex.exportItemsFlexibleSearch(""SELECT {ae.pk}, {ae.order}, {o.code}, {p.code}, {p.name[pt]}, {p.commercialname}, {ae.quantity}, {ae.desiredquantity}, {ae.confirmedquantity}, {ae.confirmedquantitysim}, {u.code}, {ae.baseprice}, {ae.totalprice}, {ae.tablepricekg}, {ae.tablepricecx}, {ae.tablepriceun}, {ae.totalpricewithst}, {ae.totaltableprice}, {ae.totalentrynetweight}, {ae.totalentrygrossweight}, {ae.refusalreason}, {ae.reasondescription}, {ae.confirmedquantityinorder}, {ae.totalentrydiscount}, {ae.selectedsimilar}, {off.Code}, {n.percentvalue}, {n.absolutevalue}, {n.secondaryabsolutevalue} FROM {AbstractOrderEntry AS ae JOIN Order AS o ON {ae.order}={o.pk} JOIN Product AS p ON {ae.product}={p.pk} JOIN Unit AS u ON {ae.unit}={u.pk} JOIN OfflineStatusEntry as off ON {ae.orderentrystatus}={off.pk} JOIN NegotiatedPriceValues AS n ON {ae.negotiatedpricevalues}={n.pk}} WHERE {ae.creationtime} BETWEEN '2019-01-01' AND '2019-12-31 23:59:59'"");"
