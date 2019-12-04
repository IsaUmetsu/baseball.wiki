書き方を変更(同点シチュエーション)  

## 旧 (正規表現)
```sql
WHERE
  on_all_base REGEXP (
    CASE
      (
        CASE
          g.top_bottom
          WHEN 1 THEN b_total - t_total
          WHEN 2 THEN t_total - b_total
        END
      )
      WHEN 1 THEN '[0]{3}'
      WHEN 2 THEN '0{2}|0[1]0'
      WHEN 3 THEN '1{2}|1[0]1'
      WHEN 4 THEN '1{3}'
      ELSE '1+'
    END
  )
  AND on_all_base REGEXP (
    CASE
      (
        CASE
          g.top_bottom
          WHEN 1 THEN b_total - t_total
          WHEN 2 THEN t_total - b_total
        END
      )
      WHEN 1 THEN '[0]{3}'
      WHEN 2 THEN '1{1}'
      WHEN 3 THEN '0{1}'
      WHEN 4 THEN '1{3}'
      ELSE '1+'
    END
  )
```

## 新 塁上の1の数をカウント
```sql
WHERE
  ROUND((SELECT (CHAR_LENGTH(g.`on_all_base`) - CHAR_LENGTH(REPLACE(g.`on_all_base`, '1', ''))) / CHAR_LENGTH('1')),
      0) = CASE (CASE g.top_bottom
    WHEN 1 THEN b_total - t_total
    WHEN 2 THEN t_total - b_total
  END)
    WHEN 1 THEN 0
    WHEN 2 THEN 1
    WHEN 3 THEN 2
    WHEN 4 THEN 3
    ELSE 4
  END
```