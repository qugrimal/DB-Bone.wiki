This page gives examples on how to access DB-Bone using Matlab. To achieve this you need an authorized access to a server with DB-Bone is running. 

### Connection to DB
conn = database('NameOfDB', 'UserName', 'PassWord', 'Vendor', 'MySQL', 'server', 'NameOfServer'); 

A query is in the form : Retrieved_Data = select(conn, query) ; where query is a chain of characters containing SQL code

### Example 1 : select all measurements in project 1 (MULTIPS) and modality 4 (RUS). This gives the values of measurements fields obtained from the modality
query = 'SELECT * FROM measurements WHERE projects = 1 AND modality = 4' ; 
data = select(conn, query) ; 

### Example 2 : this is if you want to obtain all the information (e.g. dimensions, anatomical position) on a list of samples. The first step is to create the list of samples. 

Listid = data.id ; % this is the list of samples that can be obtained from Example 1 by accessing the field .id of data

Table_sample=table ; 
for i=1:length(data.id)
    query = ['SELECT * FROM samples WHERE id = ' num2str(data.id_sample(i))];
    data_sample = select(conn, query);    
    Table_sample = [Table_sample;data_sample];
end
query = 'SELECT * FROM measurements WHERE projects = 1 AND modality = 2' ; 
data_muCT = select(conn, query) 
close(conn);