# Exportando Categorias     
   
Para exportar categorias:    
     
> $productCatalog=pifpafb2bProductCatalog    
> $productCatalogName=Pif Paf B2b Product Catalog    
> $catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online]     
>   
> INSERT_UPDATE Category;pk;code[unique=true];name[lang=pt]   
>   
> "#% impex.exportItemsFlexibleSearch(""SELECT {c.pk} FROM {Category! AS c} WHERE {c.catalogversion}=8796126052953"");"   
    
## Exportar árvore de categorias    
    
Para exportar relações de categoria pai x categoria filha:    
    
> $productCatalog=pifpafb2bProductCatalog    
> $productCatalogName=Pif Paf B2b Product Catalog    
> $catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online] 
> $supercategories=source(code, $catalogVersion)[unique=true]   
> $superCategories=superCategories(code, $catalogVersion)  
> $categories=target(code, $catalogVersion)[unique=true]      
>   
> INSERT_UPDATE CategoryCategoryRelation;pk;$supercategory;$category
>   
> "#% impex.exportItemsFlexibleSearch(""SELECT {ccr.pk},{super.code},{cat.code} FROM {CategoryCategoryRelation AS ccr JOIN Category! AS super ON {ccr.source}={super.pk} JOIN Category! AS cat ON {ccr.target}={cat.pk}} WHERE {super.catalogversion}=
8796126052953"");"  