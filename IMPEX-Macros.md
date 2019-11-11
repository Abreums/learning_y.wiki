### Macros   
   
Definição de Macros:   
   
'''IMPEX:   
   
# Macros / Replacement Parameter definitions
$productCatalog=productCatalog
$productCatalogName=Product Catalog
$catalogVersion=catalogversion(catalog(id[default=$productCatalog]),version[default=’Online’])[unique=true,default=$productCatalog:Online]
$productCatalogVersion=catalogVersion(CatalogVersion.catalog(Catalog.id[default=$productCatalog]),CatalogVersion.version[default=Online])[default=$productCatalog:Online]

# Language
$lang=pt
 