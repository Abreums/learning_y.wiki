# Exportando Categorias   

> $productCatalog=pifpafb2bProductCatalog    
> $productCatalogName=Pif Paf B2b Product Catalog    
> $catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online]     
>   
> INSERT_UPDATE Category;pk;code[unique=true];name[lang=pt]   
>   
> "#% impex.exportItemsFlexibleSearch(""SELECT {c.pk} from {Category! as c} WHERE {c.catalogversion}=8796126052953"");"   