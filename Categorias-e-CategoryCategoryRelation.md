## Categorias:

### Consultando categorias

'''   
select {c.name[pt]}, {c.code[pt]} from {Category! as c}   
'''    
Obs.: __Category!__ o ponto de exclamação faz com que as categorias filhas (especializadas) não sejam incluídas na pesquisa.   
    
## Consultando hierarquia de categorias    
'''    
Select {fat.code}, {chi.code} FROM {CategoryCategoryRelation AS ccr     
JOIN Category! as fat ON {fat.pk} = {ccr.source}     
JOIN Category! as chi ON {chi.pk} = {ccr.target}     
}     
'''    
    