
```sql
CREATE or replace FUNCTION strbit_to_vbit( b text, p_len int DEFAULT null) RETURNS varbit AS $f$
   SELECT lpad(b, l, '0')::varbit
   FROM (select CASE WHEN p_len>0 THEN p_len ELSE length(b) END) t(l)
$f$  LANGUAGE SQL IMMUTABLE;


CREATE or replace FUNCTION sizednat.prefix_length(p varbit) RETURNS int AS $f$
  SELECT COALESCE(  length(substring(p::text from '^0+')),  0  )
$f$ LANGUAGE SQL IMMUTABLE;

CREATE or replace FUNCTION sizednat.sufix_nonzero_toint(p varbit) RETURNS bigint AS $f$
  SELECT varbit_to_bigint(strbit_to_vbit(x))
  FROM ( SELECT COALESCE(  substring(p::text from '[^0][01]*$'),  '0'  )) t(x)
$f$ LANGUAGE SQL IMMUTABLE;


CREATE VIEW sizednat.sample1 AS
  SELECT sizednat.vbit_to_hbig(vbit) as hidbit_nat, vbit 
  FROM (
    select x, x::bit(3)::varbit AS vbit from generate_series(1, 7) t(x) 
    UNION select x, x::bit(4)::varbit AS vbit from generate_series(16, 31) t(x) 
    UNION select x, x::bit(9)::varbit AS vbit from generate_series(1024, 1026) t(x) 
    UNION select x, x::bit(12)::varbit AS vbit from generate_series(1023, 1025) t(x)
  ) t2
; -- select * from sizednat.sample1; -- 29 rows

SELECT hidbit_nat, vbit, sizednat.prefix_length(vbit) as pref, sizednat.sufix_nonzero_toint(vbit) as suf 
FROM sizednat.sample1
ORDER BY 2,3
limit 27;

SELECT x, vbit, varbit_to_bigint(vbit) as x_hint, sizednat.vbit_to_baseh(vbit) as natcode_base4h, sizednat.vbit_to_baseh(vbit,16) as natcode_base16h  FROM sizednat.sample1 order by vbit::text
```