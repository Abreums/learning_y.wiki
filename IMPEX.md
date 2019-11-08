# Categorias:

## Consultando categorias

'''python
select {c.name[pt]}, {c.code[pt]} from {Category! as c}
'''
## Consultando hierarquia de categorias
'''python
Select {fat.code}, {chi.code} FROM {CategoryCategoryRelation AS ccr
JOIN Category! as fat ON {fat.pk} = {ccr.source}
JOIN Category! as chi ON {chi.pk} = {ccr.target}
}
'''