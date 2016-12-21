By default id2db will execute a basic query for every unique code (feeded in idnumber). This query looks like :

    SELECT
        distinct ({login})
      FROM
        {enrollments}
      WHERE
        {code} = {*}

According to what has been entered in the other parameters, it can result in:

    SELECT
        distinct ('remoteusernamefield')
      FROM
        'remotetablename'
      WHERE
        'remotecohortfield' = 'One-code'

Now imagine that you have a more complex database structure... You can change the default query with something like :

    SELECT 
      distinct (i.login)
    FROM
        table1 t1
      inner join
        table2 t2 ON t1.id_student = t2.number
      inner join
        table3 t3 ON t3.login = t1.login
    WHERE
      t2.year = '2016'
      and t2.stage = 'E'
      and t1.courscode = {*}
    UNION
    SELECT 
      distinct (t4.login)
    FROM
        table4 t4
    WHERE
      valid_year = '2016'
      and t4.stage = 'E'
      and t4.cursuscode = {*}
In this case, 'remotetablename', 'remoteusernamefield' and 'remotecohortfield' are ignored...