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

### Produtos:
Extração de: pk + catalogVersion + code + aprovalStatus + unit + summary + description
     
> $catalog=     
> $version=     
> INSERT_UPDATE Product; pk; catalogVersion(catalog(id),version)[unique=true]; code[unique=true];  approvalStatus(itemtype(code),code)[allownull=true]; contentUnit(code); description[lang=pt]; ean; manufacturerAID; manufacturerName; name[lang=pt]; unit(code);      
>     
> "#% impex.exportItems(""SELECT {P:pk},{P:code},{P:name},{P:commercialName},{P:approvalStatus},{P:contenUnit}, {P:ean},{P:manufacturerAID},{P:manufacturerName},{P:unit},{C:name}, {CV:version} FROM {Product as P JOIN CatalogVersion as CV ON {P:catalogversion}={CV:PK} JOIN Catalog as C ON  {CV:catalog}={C:PK}} WHERE {C:id}='pifpafb2bProductCatalog' AND {CV:version}='Online'"");"
>    
    


