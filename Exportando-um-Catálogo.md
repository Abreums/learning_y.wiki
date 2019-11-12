## 1) Exportar Categorias     
   
Para exportar categorias:    
     
> $productCatalog=pifpafb2bProductCatalog    
> $productCatalogName=Pif Paf B2b Product Catalog    
> $catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online]     
>   
> INSERT_UPDATE Category;pk;code[unique=true];name[lang=pt]   
>   
> "#% impex.exportItemsFlexibleSearch(""SELECT {c.pk} FROM {Category! AS c} WHERE {c.catalogversion}=8796126052953"");"   
    
### 1.1 Exportar árvore de categorias    
    
Para exportar relações de categoria pai x categoria filha:    
    
> $productCatalog=pifpafb2bProductCatalog   
> $productCatalogName=Pif Paf B2b Product Catalog   
> $catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online]   
> $supercategories=source(code)[unique=true]   
> $categories=target(code)[unique=true]   
>      
> INSERT_UPDATE CategoryCategoryRelation;pk;$supercategories;$categories   
>   
>"#% impex.exportItemsFlexibleSearch(""SELECT {ccr.pk},{super.code},{cat.code} FROM {CategoryCategoryRelation AS ccr JOIN Category! AS super ON {ccr.source}={super.pk} JOIN Category! AS cat ON {ccr.target}={cat.pk}} WHERE {super.catalogversion}=8796126052953"");"   
>   
   
   
## Exportar os Produtos

insert_update Product; catalogVersion(catalog(id),version)[unique=true]; code[unique=true]; Europe1PriceFactory_PDG(itemtype(code),code); Europe1PriceFactory_PPG(itemtype(code),code); Europe1PriceFactory_PTG(itemtype(code),code); approvalStatus(itemtype(code),code)[allownull=true]; articleStatus[lang=de]; articleStatus[lang=en]; buyerIDS(key(itemtype(code),code)); catalog(id)[allownull=true]; contentUnit(code); data_sheet(code,catalogVersion(catalog(id),version)); deliveryTime; description[lang=de]; description[lang=en]; detail(code,catalogVersion(catalog(id),version)); ean; endLineNumber; erpGroupBuyer; erpGroupSupplier; logo(code,catalogVersion(catalog(id),version)); manufacturerAID; manufacturerName; manufacturerTypeDescription[lang=de]; manufacturerTypeDescription[lang=en]; maxOrderQuantity;minOrderQuantity; name[lang=de]; name[lang=en]; normal(code,catalogVersion(catalog(id),version)); numberContentUnits; offlineDate; onlineDate; order; orderQuantityInterval; others(code,catalogVersion(catalog(id),version)); picture(code,catalogVersion(catalog(id),version)); priceQuantity; remarks[lang=de]; remarks[lang=en]; segment[lang=de]; segment[lang=en]; specialTreatmentClasses; startLineNumber; supplierAlternativeAID; thumbnail(code,catalogVersion(catalog(id),version)); thumbnails(code,catalogVersion(catalog(id),version)); unit(code); variantType(code); variants(code,catalogVersion(catalog(id),version)); xmlcontent;
     "#% impex.exportItems(""SELECT {P:pk} FROM {Product as P}, {CatalogVersion as CV}, {Catalog as C} WHERE {P:catalogversion}={CV:PK} AND {CV:catalog}={C:PK} AND {C:id}='$catalog' AND {CV:version}='$version'"", Collections.EMPTY_MAP, Collections.singletonList( Item.class ), true, true, -1, -1  );"

