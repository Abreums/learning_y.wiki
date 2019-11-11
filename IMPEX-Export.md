### Exportando dados por IMPEX   
   
'''   
"#% impex.setLocale( new Locale( ""en"" , """" ) );"
   
$indexType=electronicsProductType   
$catalogId=electronicsProductCatalog   
$version=Online   
$searchProfile=commercesearch-electronics   

"#% impex.setTargetFile( ""PromotedItem.csv"" );"   
   
INSERT SolrHeroProductDef2ProductRelation;&promotedItem;target(code);source(category(code))   
   
"#% impex.exportItemsFlexibleSearch(   \   
   ""SELECT {HP2P:PK}                  \   
FROM                                   \   
     {SolrHeroProductDef2ProductRelation as HP2P}   \   
   , {SolrHeroProductDefinition as HP}              \   
   , {SolrIndexedType as IT}                        \   
   , {CatalogVersion as CV}                         \   
   , {Catalog as C}                                 \   
WHERE                                               \   
       {HP2P:source}={HP:PK}                        \   
   AND {HP:indexedType}={IT:PK}                     \   
   AND {IT:identifier}='$indexType'                 \    
   AND {HP:catalogVersion}={CV:PK}                  \   
   AND {CV:version}='$version'                      \   
   AND {CV:catalog}={C:PK}                          \   
   AND {C:id}='$catalogId'                          \   
     ""  );"   
   
## Buscando árvore de categorias

'''   
"#% impex.setLocale( new Locale( ""pt"" , """" ) );"

# Macros / Replacement Parameter definitions
$productCatalog=pifpafb2bProductCatalog
$productCatalogName=Pif Paf B2b Product Catalog
$catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online]
$supercategories=source(code, $catalogVersion)[unique=true]
$categories=target(code, $catalogVersion)[unique=true]
$catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default='Online'])[unique=true,default=$productCatalog:Online]
$lang=en

# Insert Categories
INSERT_UPDATE CategoryCategoryRelation ; $categories       ; $supercategories

"#% impex.exportItemsFlexibleSearch( ""SELECT {fat.code}, {chi.code} FROM {CategoryCategoryRelation AS ccr JOIN Category! as fat ON {fat.pk} = {ccr.source} JOIN Category! as chi ON {chi.pk} = {ccr.target}} WHERE {duplicate}='false'"")"

   
'''
