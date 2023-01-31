# PostgreSQL partitioning example

Example SQL:

    -- Table test.wage_data with paritions for year and quarter
    -- Master table no data

    CREATE TABLE test.wage_data
    (
      ssn text,
      name_first text,
      name_middle text,
      name_last text,
      state text,
      empr_no text,
      seinunit text,
      ein text,
      year bigint,
      quarter bigint,
      wage bigint,
      hours bigint,
      weeks bigint,
      id bigserial NOT NULL,
      wage_data_person_id bigint,
      CONSTRAINT wage_data_pkey PRIMARY KEY (id)
    )

    create table test.wage_data_2005Q1 (
    check (year=2005 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2005Q2 (
    check (year=2005 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2005Q3 (
    check (year=2005 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2005Q4 (
    check (year=2005 and quarter=4 )
    ) INHERITS (test.wage_data);



    INSERT INTO test.wage_data_2005Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2005 AND QUARTER=1;

    INSERT INTO test.wage_data_2005Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2005 AND QUARTER=2;

    INSERT INTO test.wage_data_2005Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2005 AND QUARTER=3;

    INSERT INTO test.wage_data_2005Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2005 AND QUARTER=4;

    create table test.wage_data_2006Q1 (
    check (year=2006 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2006Q2 (
    check (year=2006 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2006Q3 (
    check (year=2006 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2006Q4 (
    check (year=2006 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2006Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2006 AND QUARTER=1;

    INSERT INTO test.wage_data_2006Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2006 AND QUARTER=2;

    INSERT INTO test.wage_data_2006Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2006 AND QUARTER=3;

    INSERT INTO test.wage_data_2006Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2006 AND QUARTER=4;

    create table test.wage_data_2007Q1 (
    check (year=2007 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2007Q2 (
    check (year=2007 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2007Q3 (
    check (year=2007 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2007Q4 (
    check (year=2007 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2007Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2007 AND QUARTER=1;

    INSERT INTO test.wage_data_2007Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2007 AND QUARTER=2;

    INSERT INTO test.wage_data_2007Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2007 AND QUARTER=3;

    INSERT INTO test.wage_data_2007Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2007 AND QUARTER=4;



    create table test.wage_data_2008Q1 (
    check (year=2008 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2008Q2 (
    check (year=2008 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2008Q3 (
    check (year=2008 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2008Q4 (
    check (year=2008 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2008Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2008 AND QUARTER=1;

    INSERT INTO test.wage_data_2008Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2008 AND QUARTER=2;

    INSERT INTO test.wage_data_2008Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2008 AND QUARTER=3;

    INSERT INTO test.wage_data_2008Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2008 AND QUARTER=4;

    create table test.wage_data_2009Q1 (
    check (year=2009 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2009Q2 (
    check (year=2009 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2009Q3 (
    check (year=2009 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2009Q4 (
    check (year=2009 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2009Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2009 AND QUARTER=1;

    INSERT INTO test.wage_data_2009Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2009 AND QUARTER=2;

    INSERT INTO test.wage_data_2009Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2009 AND QUARTER=3;

    INSERT INTO test.wage_data_2009Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2009 AND QUARTER=4;

    create table test.wage_data_2010Q1 (
    check (year=2010 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2010Q2 (
    check (year=2010 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2010Q3 (
    check (year=2010 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2010Q4 (
    check (year=2010 and quarter=4 )
    ) INHERITS (test.wage_data);



    INSERT INTO test.wage_data_2010Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2010 AND QUARTER=1;

    INSERT INTO test.wage_data_2010Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2010 AND QUARTER=2;

    INSERT INTO test.wage_data_2010Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2010 AND QUARTER=3;

    INSERT INTO test.wage_data_2010Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2010 AND QUARTER=4;

    create table test.wage_data_2011Q1 (
    check (year=2011 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2011Q2 (
    check (year=2011 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2011Q3 (
    check (year=2011 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2011Q4 (
    check (year=2011 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2011Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2011 AND QUARTER=1;

    INSERT INTO test.wage_data_2011Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2011 AND QUARTER=2;

    INSERT INTO test.wage_data_2011Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2011 AND QUARTER=3;

    INSERT INTO test.wage_data_2011Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2011 AND QUARTER=4;

    create table test.wage_data_2012Q1 (
    check (year=2012 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2012Q2 (
    check (year=2012 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2012Q3 (
    check (year=2012 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2012Q4 (
    check (year=2012 and quarter=4 )
    ) INHERITS (test.wage_data);



    INSERT INTO test.wage_data_2012Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2012 AND QUARTER=1;

    INSERT INTO test.wage_data_2012Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2012 AND QUARTER=2;

    INSERT INTO test.wage_data_2012Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2012 AND QUARTER=3;

    INSERT INTO test.wage_data_2012Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2012 AND QUARTER=4;

    create table test.wage_data_2013Q1 (
    check (year=2013 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2013Q2 (
    check (year=2013 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2013Q3 (
    check (year=2013 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2013Q4 (
    check (year=2013 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2013Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2013 AND QUARTER=1;

    INSERT INTO test.wage_data_2013Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2013 AND QUARTER=2;

    INSERT INTO test.wage_data_2013Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2013 AND QUARTER=3;

    INSERT INTO test.wage_data_2013Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2013 AND QUARTER=4;

    create table test.wage_data_2014Q1 (
    check (year=2014 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2014Q2 (
    check (year=2014 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2014Q3 (
    check (year=2014 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2014Q4 (
    check (year=2014 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2014Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2014 AND QUARTER=1;

    INSERT INTO test.wage_data_2014Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2014 AND QUARTER=2;

    INSERT INTO test.wage_data_2014Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2014 AND QUARTER=3;

    INSERT INTO test.wage_data_2014Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2014 AND QUARTER=4;

    create table test.wage_data_2015Q1 (
    check (year=2015 and quarter=1 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2015Q2 (
    check (year=2015 and quarter=2 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2015Q3 (
    check (year=2015 and quarter=3 )
    ) INHERITS (test.wage_data);

    create table test.wage_data_2015Q4 (
    check (year=2015 and quarter=4 )
    ) INHERITS (test.wage_data);

    INSERT INTO test.wage_data_2015Q1 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2015 AND QUARTER=1;

    INSERT INTO test.wage_data_2015Q2 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2015 AND QUARTER=2;

    INSERT INTO test.wage_data_2015Q3 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2015 AND QUARTER=3;

    INSERT INTO test.wage_data_2015Q4 (ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id )
    SELECT ssn , name_first , name_middle ,
      name_last ,  state ,  empr_no ,  seinunit ,  ein ,  year ,  quarter ,
      wage ,  hours ,  weeks ,  id ,  wage_data_person_id
    FROM work.wage_data
    WHERE YEAR=2015 AND QUARTER=4;



    create index wage_data_2005Q1_SSN on test.wage_data_2005Q1(ssn);
    create index wage_data_2005Q2_SSN on test.wage_data_2005Q2(ssn);
    create index wage_data_2005Q3_SSN on test.wage_data_2005Q3(ssn);
    create index wage_data_2005Q4_SSN on test.wage_data_2005Q4(ssn);

    create index wage_data_2006Q1_SSN on test.wage_data_2006Q1(ssn);
    create index wage_data_2006Q2_SSN on test.wage_data_2006Q2(ssn);
    create index wage_data_2006Q3_SSN on test.wage_data_2006Q3(ssn);
    create index wage_data_2006Q4_SSN on test.wage_data_2006Q4(ssn);

    create index wage_data_2007Q1_SSN on test.wage_data_2007Q1(ssn);
    create index wage_data_2007Q2_SSN on test.wage_data_2007Q2(ssn);
    create index wage_data_2007Q3_SSN on test.wage_data_2007Q3(ssn);
    create index wage_data_2007Q4_SSN on test.wage_data_2007Q4(ssn);

    create index wage_data_2008Q1_SSN on test.wage_data_2008Q1(ssn);
    create index wage_data_2008Q2_SSN on test.wage_data_2008Q2(ssn);
    create index wage_data_2008Q3_SSN on test.wage_data_2008Q3(ssn);
    create index wage_data_2008Q4_SSN on test.wage_data_2008Q4(ssn);

    create index wage_data_2009Q1_SSN on test.wage_data_2009Q1(ssn);
    create index wage_data_2009Q2_SSN on test.wage_data_2009Q2(ssn);
    create index wage_data_2009Q3_SSN on test.wage_data_2009Q3(ssn);
    create index wage_data_2009Q4_SSN on test.wage_data_2009Q4(ssn);

    create index wage_data_2010Q1_SSN on test.wage_data_2010Q1(ssn);
    create index wage_data_2010Q2_SSN on test.wage_data_2010Q2(ssn);
    create index wage_data_2010Q3_SSN on test.wage_data_2010Q3(ssn);
    create index wage_data_2010Q4_SSN on test.wage_data_2010Q4(ssn);

    create index wage_data_2011Q1_SSN on test.wage_data_2011Q1(ssn);
    create index wage_data_2011Q2_SSN on test.wage_data_2011Q2(ssn);
    create index wage_data_2011Q3_SSN on test.wage_data_2011Q3(ssn);
    create index wage_data_2011Q4_SSN on test.wage_data_2011Q4(ssn);

    create index wage_data_2012Q1_SSN on test.wage_data_2012Q1(ssn);
    create index wage_data_2012Q2_SSN on test.wage_data_2012Q2(ssn);
    create index wage_data_2012Q3_SSN on test.wage_data_2012Q3(ssn);
    create index wage_data_2012Q4_SSN on test.wage_data_2012Q4(ssn);

    create index wage_data_2013Q1_SSN on test.wage_data_2013Q1(ssn);
    create index wage_data_2013Q2_SSN on test.wage_data_2013Q2(ssn);
    create index wage_data_2013Q3_SSN on test.wage_data_2013Q3(ssn);
    create index wage_data_2013Q4_SSN on test.wage_data_2013Q4(ssn);

    create index wage_data_2014Q1_SSN on test.wage_data_2014Q1(ssn);
    create index wage_data_2014Q2_SSN on test.wage_data_2Q14Q2(ssn);
    create index wage_data_2014Q3_SSN on test.wage_data_2014Q3(ssn);
    create index wage_data_2014Q4_SSN on test.wage_data_2014Q4(ssn);

    create index wage_data_2015Q1_SSN on test.wage_data_2015Q1(ssn);
    create index wage_data_2015Q2_SSN on test.wage_data_2015Q2(ssn);
    create index wage_data_2015Q3_SSN on test.wage_data_2015Q3(ssn);
    create index wage_data_2015Q4_SSN on test.wage_data_2015Q4(ssn);

    create index wage_data_2005Q1_empr_no on test.wage_data_2005Q1(empr_no);
    create index wage_data_2005Q2_empr_no on test.wage_data_2005Q2(empr_no);
    create index wage_data_2005Q3_empr_no on test.wage_data_2005Q3(empr_no);
    create index wage_data_2005Q4_empr_no on test.wage_data_2005Q4(empr_no);

    create index wage_data_2006Q1_empr_no on test.wage_data_2006Q1(empr_no);
    create index wage_data_2006Q2_empr_no on test.wage_data_2006Q2(empr_no);
    create index wage_data_2006Q3_empr_no on test.wage_data_2006Q3(empr_no);
    create index wage_data_2006Q4_empr_no on test.wage_data_2006Q4(empr_no);

    create index wage_data_2007Q1_empr_no on test.wage_data_2007Q1(empr_no);
    create index wage_data_2007Q2_empr_no on test.wage_data_2007Q2(empr_no);
    create index wage_data_2007Q3_empr_no on test.wage_data_2007Q3(empr_no);
    create index wage_data_2007Q4_empr_no on test.wage_data_2007Q4(empr_no);

    create index wage_data_2008Q1_empr_no on test.wage_data_2008Q1(empr_no);
    create index wage_data_2008Q2_empr_no on test.wage_data_2008Q2(empr_no);
    create index wage_data_2008Q3_empr_no on test.wage_data_2008Q3(empr_no);
    create index wage_data_2008Q4_empr_no on test.wage_data_2008Q4(empr_no);

    create index wage_data_2009Q1_empr_no on test.wage_data_2009Q1(empr_no);
    create index wage_data_2009Q2_empr_no on test.wage_data_2009Q2(empr_no);
    create index wage_data_2009Q3_empr_no on test.wage_data_2009Q3(empr_no);
    create index wage_data_2009Q4_empr_no on test.wage_data_2009Q4(empr_no);

    create index wage_data_2010Q1_empr_no on test.wage_data_2010Q1(empr_no);
    create index wage_data_2010Q2_empr_no on test.wage_data_2010Q2(empr_no);
    create index wage_data_2010Q3_empr_no on test.wage_data_2010Q3(empr_no);
    create index wage_data_2010Q4_empr_no on test.wage_data_2010Q4(empr_no);

    create index wage_data_2011Q1_empr_no on test.wage_data_2011Q1(empr_no);
    create index wage_data_2011Q2_empr_no on test.wage_data_2011Q2(empr_no);
    create index wage_data_2011Q3_empr_no on test.wage_data_2011Q3(empr_no);
    create index wage_data_2011Q4_empr_no on test.wage_data_2011Q4(empr_no);

    create index wage_data_2012Q1_empr_no on test.wage_data_2012Q1(empr_no);
    create index wage_data_2012Q2_empr_no on test.wage_data_2012Q2(empr_no);
    create index wage_data_2012Q3_empr_no on test.wage_data_2012Q3(empr_no);
    create index wage_data_2012Q4_empr_no on test.wage_data_2012Q4(empr_no);

    create index wage_data_2013Q1_empr_no on test.wage_data_2013Q1(empr_no);
    create index wage_data_2013Q2_empr_no on test.wage_data_2013Q2(empr_no);
    create index wage_data_2013Q3_empr_no on test.wage_data_2013Q3(empr_no);
    create index wage_data_2013Q4_empr_no on test.wage_data_2013Q4(empr_no);

    create index wage_data_2014Q1_empr_no on test.wage_data_2014Q1(empr_no);
    create index wage_data_2014Q2_empr_no on test.wage_data_2Q14Q2(empr_no);
    create index wage_data_2014Q3_empr_no on test.wage_data_2014Q3(empr_no);
    create index wage_data_2014Q4_empr_no on test.wage_data_2014Q4(empr_no);

    create index wage_data_2015Q1_empr_no on test.wage_data_2015Q1(empr_no);
    create index wage_data_2015Q2_empr_no on test.wage_data_2015Q2(empr_no);
    create index wage_data_2015Q3_empr_no on test.wage_data_2015Q3(empr_no);
    create index wage_data_2015Q4_empr_no on test.wage_data_2015Q4(empr_no);

    create index wage_data_2005Q1_ein on test.wage_data_2005Q1(ein);
    create index wage_data_2005Q2_ein on test.wage_data_2005Q2(ein);
    create index wage_data_2005Q3_ein on test.wage_data_2005Q3(ein);
    create index wage_data_2005Q4_ein on test.wage_data_2005Q4(ein);

    create index wage_data_2006Q1_ein on test.wage_data_2006Q1(ein);
    create index wage_data_2006Q2_ein on test.wage_data_2006Q2(ein);
    create index wage_data_2006Q3_ein on test.wage_data_2006Q3(ein);
    create index wage_data_2006Q4_ein on test.wage_data_2006Q4(ein);

    create index wage_data_2007Q1_ein on test.wage_data_2007Q1(ein);
    create index wage_data_2007Q2_ein on test.wage_data_2007Q2(ein);
    create index wage_data_2007Q3_ein on test.wage_data_2007Q3(ein);
    create index wage_data_2007Q4_ein on test.wage_data_2007Q4(ein);

    create index wage_data_2008Q1_ein on test.wage_data_2008Q1(ein);
    create index wage_data_2008Q2_ein on test.wage_data_2008Q2(ein);
    create index wage_data_2008Q3_ein on test.wage_data_2008Q3(ein);
    create index wage_data_2008Q4_ein on test.wage_data_2008Q4(ein);

    create index wage_data_2009Q1_ein on test.wage_data_2009Q1(ein);
    create index wage_data_2009Q2_ein on test.wage_data_2009Q2(ein);
    create index wage_data_2009Q3_ein on test.wage_data_2009Q3(ein);
    create index wage_data_2009Q4_ein on test.wage_data_2009Q4(ein);

    create index wage_data_2010Q1_ein on test.wage_data_2010Q1(ein);
    create index wage_data_2010Q2_ein on test.wage_data_2010Q2(ein);
    create index wage_data_2010Q3_ein on test.wage_data_2010Q3(ein);
    create index wage_data_2010Q4_ein on test.wage_data_2010Q4(ein);

    create index wage_data_2011Q1_ein on test.wage_data_2011Q1(ein);
    create index wage_data_2011Q2_ein on test.wage_data_2011Q2(ein);
    create index wage_data_2011Q3_ein on test.wage_data_2011Q3(ein);
    create index wage_data_2011Q4_ein on test.wage_data_2011Q4(ein);

    create index wage_data_2012Q1_ein on test.wage_data_2012Q1(ein);
    create index wage_data_2012Q2_ein on test.wage_data_2012Q2(ein);
    create index wage_data_2012Q3_ein on test.wage_data_2012Q3(ein);
    create index wage_data_2012Q4_ein on test.wage_data_2012Q4(ein);

    create index wage_data_2013Q1_ein on test.wage_data_2013Q1(ein);
    create index wage_data_2013Q2_ein on test.wage_data_2013Q2(ein);
    create index wage_data_2013Q3_ein on test.wage_data_2013Q3(ein);
    create index wage_data_2013Q4_ein on test.wage_data_2013Q4(ein);

    create index wage_data_2014Q1_ein on test.wage_data_2014Q1(ein);
    create index wage_data_2014Q2_ein on test.wage_data_2Q14Q2(ein);
    create index wage_data_2014Q3_ein on test.wage_data_2014Q3(ein);
    create index wage_data_2014Q4_ein on test.wage_data_2014Q4(ein);

    create index wage_data_2015Q1_ein on test.wage_data_2015Q1(ein);
    create index wage_data_2015Q2_ein on test.wage_data_2015Q2(ein);
    create index wage_data_2015Q3_ein on test.wage_data_2015Q3(ein);
    create index wage_data_2015Q4_ein on test.wage_data_2015Q4(ein);

    create index wage_data_2005Q1_year on test.wage_data_2005Q1(year);
    create index wage_data_2005Q2_year on test.wage_data_2005Q2(year);
    create index wage_data_2005Q3_year on test.wage_data_2005Q3(year);
    create index wage_data_2005Q4_year on test.wage_data_2005Q4(year);

    create index wage_data_2006Q1_year on test.wage_data_2006Q1(year);
    create index wage_data_2006Q2_year on test.wage_data_2006Q2(year);
    create index wage_data_2006Q3_year on test.wage_data_2006Q3(year);
    create index wage_data_2006Q4_year on test.wage_data_2006Q4(year);

    create index wage_data_2007Q1_year on test.wage_data_2007Q1(year);
    create index wage_data_2007Q2_year on test.wage_data_2007Q2(year);
    create index wage_data_2007Q3_year on test.wage_data_2007Q3(year);
    create index wage_data_2007Q4_year on test.wage_data_2007Q4(year);

    create index wage_data_2008Q1_year on test.wage_data_2008Q1(year);
    create index wage_data_2008Q2_year on test.wage_data_2008Q2(year);
    create index wage_data_2008Q3_year on test.wage_data_2008Q3(year);
    create index wage_data_2008Q4_year on test.wage_data_2008Q4(year);

    create index wage_data_2009Q1_year on test.wage_data_2009Q1(year);
    create index wage_data_2009Q2_year on test.wage_data_2009Q2(year);
    create index wage_data_2009Q3_year on test.wage_data_2009Q3(year);
    create index wage_data_2009Q4_year on test.wage_data_2009Q4(year);

    create index wage_data_2010Q1_year on test.wage_data_2010Q1(year);
    create index wage_data_2010Q2_year on test.wage_data_2010Q2(year);
    create index wage_data_2010Q3_year on test.wage_data_2010Q3(year);
    create index wage_data_2010Q4_year on test.wage_data_2010Q4(year);

    create index wage_data_2011Q1_year on test.wage_data_2011Q1(year);
    create index wage_data_2011Q2_year on test.wage_data_2011Q2(year);
    create index wage_data_2011Q3_year on test.wage_data_2011Q3(year);
    create index wage_data_2011Q4_year on test.wage_data_2011Q4(year);

    create index wage_data_2012Q1_year on test.wage_data_2012Q1(year);
    create index wage_data_2012Q2_year on test.wage_data_2012Q2(year);
    create index wage_data_2012Q3_year on test.wage_data_2012Q3(year);
    create index wage_data_2012Q4_year on test.wage_data_2012Q4(year);

    create index wage_data_2013Q1_year on test.wage_data_2013Q1(year);
    create index wage_data_2013Q2_year on test.wage_data_2013Q2(year);
    create index wage_data_2013Q3_year on test.wage_data_2013Q3(year);
    create index wage_data_2013Q4_year on test.wage_data_2013Q4(year);

    create index wage_data_2014Q1_year on test.wage_data_2014Q1(year);
    create index wage_data_2014Q2_year on test.wage_data_2Q14Q2(year);
    create index wage_data_2014Q3_year on test.wage_data_2014Q3(year);
    create index wage_data_2014Q4_year on test.wage_data_2014Q4(year);

    create index wage_data_2015Q1_year on test.wage_data_2015Q1(year);
    create index wage_data_2015Q2_year on test.wage_data_2015Q2(year);
    create index wage_data_2015Q3_year on test.wage_data_2015Q3(year);
    create index wage_data_2015Q4_year on test.wage_data_2015Q4(year);

    create index wage_data_2005Q1_quarter on test.wage_data_2005Q1(quarter);
    create index wage_data_2005Q2_quarter on test.wage_data_2005Q2(quarter);
    create index wage_data_2005Q3_quarter on test.wage_data_2005Q3(quarter);
    create index wage_data_2005Q4_quarter on test.wage_data_2005Q4(quarter);

    create index wage_data_2006Q1_quarter on test.wage_data_2006Q1(quarter);
    create index wage_data_2006Q2_quarter on test.wage_data_2006Q2(quarter);
    create index wage_data_2006Q3_quarter on test.wage_data_2006Q3(quarter);
    create index wage_data_2006Q4_quarter on test.wage_data_2006Q4(quarter);

    create index wage_data_2007Q1_quarter on test.wage_data_2007Q1(quarter);
    create index wage_data_2007Q2_quarter on test.wage_data_2007Q2(quarter);
    create index wage_data_2007Q3_quarter on test.wage_data_2007Q3(quarter);
    create index wage_data_2007Q4_quarter on test.wage_data_2007Q4(quarter);

    create index wage_data_2008Q1_quarter on test.wage_data_2008Q1(quarter);
    create index wage_data_2008Q2_quarter on test.wage_data_2008Q2(quarter);
    create index wage_data_2008Q3_quarter on test.wage_data_2008Q3(quarter);
    create index wage_data_2008Q4_quarter on test.wage_data_2008Q4(quarter);

    create index wage_data_2009Q1_quarter on test.wage_data_2009Q1(quarter);
    create index wage_data_2009Q2_quarter on test.wage_data_2009Q2(quarter);
    create index wage_data_2009Q3_quarter on test.wage_data_2009Q3(quarter);
    create index wage_data_2009Q4_quarter on test.wage_data_2009Q4(quarter);

    create index wage_data_2010Q1_quarter on test.wage_data_2010Q1(quarter);
    create index wage_data_2010Q2_quarter on test.wage_data_2010Q2(quarter);
    create index wage_data_2010Q3_quarter on test.wage_data_2010Q3(quarter);
    create index wage_data_2010Q4_quarter on test.wage_data_2010Q4(quarter);

    create index wage_data_2011Q1_quarter on test.wage_data_2011Q1(quarter);
    create index wage_data_2011Q1_quarter on test.wage_data_2011Q2(quarter);
    create index wage_data_2011Q3_quarter on test.wage_data_2011Q3(quarter);
    create index wage_data_2011Q4_quarter on test.wage_data_2011Q4(quarter);

    create index wage_data_2012Q1_quarter on test.wage_data_2012Q1(quarter);
    create index wage_data_2012Q2_quarter on test.wage_data_2012Q2(quarter);
    create index wage_data_2012Q3_quarter on test.wage_data_2012Q3(quarter);
    create index wage_data_2012Q4_quarter on test.wage_data_2012Q4(quarter);

    create index wage_data_2013Q1_quarter on test.wage_data_2013Q1(quarter);
    create index wage_data_2013Q2_quarter on test.wage_data_2013Q2(quarter);
    create index wage_data_2013Q3_quarter on test.wage_data_2013Q3(quarter);
    create index wage_data_2013Q4_quarter on test.wage_data_2013Q4(quarter);

    create index wage_data_2014Q1_quarter on test.wage_data_2014Q1(quarter);
    create index wage_data_2014Q2_quarter on test.wage_data_2Q14Q2(quarter);
    create index wage_data_2014Q3_quarter on test.wage_data_2014Q3(quarter);
    create index wage_data_2014Q4_quarter on test.wage_data_2014Q4(quarter);

    create index wage_data_2015Q1_quarter on test.wage_data_2015Q1(quarter);
    create index wage_data_2015Q2_quarter on test.wage_data_2015Q2(quarter);
    create index wage_data_2015Q3_quarter on test.wage_data_2015Q3(quarter);
    create index wage_data_2015Q4_quarter on test.wage_data_2015Q4(quarter);


    /*Timing is on.
    SELECT YEAR, QUARTER, count(distinct EIN) EIN, count(distinct empr_no) empr_no, COUNT( distinct SSN)
    appliedda-> FROM test.wage_data
    appliedda-> where YEAR=2015 and Quarter=1
    appliedda-> group by YEAR, QUARTER;

    Time: 108300.687 ms
    */

    \timing
    SELECT YEAR, QUARTER, count(distinct EIN) EIN, count(distinct empr_no) empr_no, COUNT( distinct SSN)
    FROM work.wage_data
    where YEAR=2015 and Quarter=1
    group by YEAR, QUARTER;

    /*
    appliedda=> SELECT YEAR, QUARTER, count(distinct EIN) EIN, count(distinct empr_no) empr_no, COUNT( distinct SSN)
    appliedda-> FROM work.wage_data
    appliedda-> where YEAR=2015 and Quarter=1
    appliedda-> group by YEAR, QUARTER;

    Time: 151318.428 ms
    */

    --28.43% increase in query execution time
    --same results

## Python code to create all those commands

Example Python Code:

    ‘''
    - build out partitioning on year and quarter.

        - create parent table (no indexes):
    ‘’'
     
    # actually do updates?
    do_updates = False

    # name of partent partition table
    parent_partition_table_name = work_db_table + "_partitioned"

    # get list of columns in current table.
    sql_string = "SELECT * FROM " + schema_name + "." + work_db_table + " LIMIT 1;"
    temp_df = pandas.read_sql( sql_string, con = pgsql_engine )

    # column list - eventually read from first line of CSV.
    column_name_list = temp_df.columns.values.tolist()

    print( "Column names: " + str( len( column_name_list ) ) )

    sql_string = ""

    # create the CREATE TABLE statement.
    sql_string = "CREATE TABLE " + schema_name + "." + parent_partition_table_name
    sql_string += "( LIKE " + schema_name + "." + work_db_table + " INCLUDING DEFAULTS INCLUDING CONSTRAINTS );"

    print( "CREATE partitioned parent table: " + sql_string )

    # run SQL
    if ( do_updates == True ):
        
        pgsql_cursor.execute( sql_string )
        pgsql_connection.commit()
        
    #-- END check to see if we do updates --#

    #temp_df = pandas.read_sql( sql_string, con = pgsql_engine )
    #temp_length = len( temp_df )
    #temp_df.head( n = temp_length )

    print( "====> " + str( sql_string ) + " completed at " + str( datetime.datetime.now() ) )
      
    ‘''
        - get list of distinct year + quarter pairs from full table.
    ‘’'
     
    # get distinct year + quarter
    sql_string = ""
    current_row = None
    current_year = None
    current_quarter = None
    year_to_quarter_list_map = {}
    quarter_list = []

    # create the CREATE TABLE statement.
    sql_string = "SELECT DISTINCT year, quarter"
    sql_string += " FROM " + schema_name + "." + work_db_table
    sql_string += " ORDER BY year ASC, quarter ASC"
    sql_string += ";"

    print( "SQL: " + sql_string )

    # run SQL
    pgsql_cursor.execute( sql_string )

    # loop over results
    for current_row in pgsql_cursor:
        
        # get values
        current_year = current_row[ "year" ]
        current_quarter = current_row[ "quarter" ]
        
        print( "==> " + str( current_year ) + "Q" + str( current_quarter ) )
        
        # get quarter list
        quarter_list = year_to_quarter_list_map.get( current_year, [] )

        # if quarter not already in list, add it.
        if current_quarter not in quarter_list:
            
            # append it.
            quarter_list.append( current_quarter )
            
        #-- END check to see if current_quarter in list. --#
        
        # put it back in the map.
        year_to_quarter_list_map[ current_year ] = quarter_list
        
    #-- END loop over year+quarter --#

    #temp_df = pandas.read_sql( sql_string, con = pgsql_engine )
    #temp_length = len( temp_df )
    #temp_df.head( n = temp_length )

    print( "year-to-quarter map: " + str( year_to_quarter_list_map ) )
    print( "====> " + str( sql_string ) + " completed at " + str( datetime.datetime.now() ) )

    ‘''
        - for each year + quarter
    ‘’'

    # declare variables
    current_year = None
    current_quarter = None
    sql_string = None
    column_names_to_copy_list = None
    current_column_name = None

    # loop over years and quarter lists.
    for current_year, quarter_list in six.iteritems( year_to_quarter_list_map ):

        # For each quarter:
        for current_quarter in quarter_list:
            
            # generate partition table name
            partition_table_name = work_db_table + "_" + str( current_year ) + "Q" + str( current_quarter )

            # ==> 1) create partition table
            sql_string = "CREATE TABLE " + schema_name + "." + partition_table_name
            sql_string += " ( CHECK ( year = " + str( current_year ) + " and quarter = " + str( current_quarter ) + " ) )"
            sql_string += " INHERITS ( " + schema_name + "." + parent_partition_table_name + " )"
            sql_string += ";"

            print( "==> CREATE partition table: " + sql_string )

            if ( do_updates == True ):

                pgsql_cursor.execute( sql_string )
                pgsql_connection.commit()

            #-- END check to see if we do updates --#

            #temp_df = pandas.read_sql( sql_string, con = pgsql_engine )
            #temp_length = len( temp_df )
            #temp_df.head( n = temp_length )

            print( "====> " + str( sql_string ) + " completed at " + str( datetime.datetime.now() ) )
            
            # ==> 2) populate it:
            sql_string = "INSERT INTO " + schema_name + "." + partition_table_name
            
            # loop over column names to build list of those we will copy.
            column_names_to_copy_list = []
            for current_column_name in column_name_list:
                
                # make sure we don't copy id.
                if current_column_name != "id":
                    
                    column_names_to_copy_list.append( current_column_name )
                    
                #-- END check to see if ID. --#
            
            #-- END loop over column names --#
                
            # add list of column names for insert.
            sql_string += " ( " + ", ".join( column_names_to_copy_list ) + " )"
            
            # build SELECT to retrieve values from master table.
            sql_string += "SELECT " + ", ".join( column_names_to_copy_list )
            sql_string += " FROM " + schema_name + "." + work_db_table
            sql_string += " WHERE year = " + str( current_year ) + " AND quarter = " + str( current_quarter )
            
            # end the statement
            sql_string += ";"

            print( "==> populate partition table: " + sql_string )

            if ( do_updates == True ):

                pgsql_cursor.execute( sql_string )
                pgsql_connection.commit()

            #-- END check to see if we do updates --#

            #temp_df = pandas.read_sql( sql_string, con = pgsql_engine )
            #temp_length = len( temp_df )
            #temp_df.head( n = temp_length )

            print( "====> " + str( sql_string ) + " completed at " + str( datetime.datetime.now() ) )    
            
            # ==> 3) create indexes
            table_name = partition_table_name
            do_run_sql = do_updates
            sql_string = ""

            # year
            create_index( table_name,
                          [ "year", ],
                          schema_IN = schema_name,
                          do_run_sql_IN = do_run_sql,
                          connection_IN = pgsql_connection,
                          cursor_IN = pgsql_cursor )

            # quarter
            create_index( table_name,
                          [ "quarter", ],
                          schema_IN = schema_name,
                          do_run_sql_IN = do_run_sql,
                          connection_IN = pgsql_connection,
                          cursor_IN = pgsql_cursor )
                          
        #-- END loop over quarter list. --#
            
    #-- END loop over year + quarter_list --#
