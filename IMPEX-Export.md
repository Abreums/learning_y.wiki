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


