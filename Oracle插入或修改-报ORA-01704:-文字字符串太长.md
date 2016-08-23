
### Oracle插入或修改 报ORA-01704: 文字字符串太长
```
insert into article(id,title,content) values(1,'标题','长字符串');
```
修改成如下
```
declare
    content clob;
begin
  content := '长字符串';
  insert into article(id,title,content) values(1,'标题',content );
end;
```
### oracle 查看一个表中所有的字段名称
```
select column_name from user_tab_columns where table_name='table_name';
```

