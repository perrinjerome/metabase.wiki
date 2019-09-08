

For the records, to reproduce this, I did:

1. create a sqlite database with this snippet:

```bash
echo | sqlite3 repro_7910.sqlite << EOF
  CREATE TABLE repro_7910 (d int);
  INSERT INTO repro_7910 (d) VALUES(strftime('%s', 'now'));
  INSERT INTO repro_7910 (d) VALUES (NULL);
EOF
```

2. add the base in metabase
3. configure the column `d` to be of type timestamp
4. visualize histogram of count of rows group by `d` by year, make sure the label on x axis and the tooltip display current year:

![image](https://user-images.githubusercontent.com/521510/64483356-87842a80-d23b-11e9-9749-d6d87597b7d6.png)
