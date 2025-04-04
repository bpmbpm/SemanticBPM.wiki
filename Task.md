# Task1 TreeView_TriG
**Общая постановка задачи TreeView from TriG**  
visioOntoVAD_VAD3b.vsdm лист trig  
Создать вручную (без парсинга графических форматов и генерации TriG) набор TriG и по ним построить TreeView: 
![TreeView from TriG](https://github.com/bpmbpm/SemanticBPM/blob/main/docs/images/process_codification/task1.png)  
**Рис. TreeView from TriG**  
В идеале SPARQL запросы в какой-либо js-библиотеке (rdflib.js не поддерживает TriG, в n3.js нет SPARQL), формирование TreeView тоже желательно через js-библиотеку. Конечно TreeView не теги ul и li и CSS [как тут](https://www.w3schools.com/howto/howto_js_treeview.asp), а типа [такого](https://github.com/justinchmura/js-treeview).  

Папки:
- Сборку можно складывать в implementations: https://github.com/bpmbpm/SemanticBPM/tree/main/implementations/treeview   
- Примеры TreeView можно положить в samples: https://github.com/bpmbpm/SemanticBPM/tree/main/samples/treeview  
- Требования можно детализировать в requirements: https://github.com/bpmbpm/SemanticBPM/blob/main/requirements/treeview.md  

https://github.com/bpmbpm/doc/tree/main/test/treeview/jsTree_n3/2