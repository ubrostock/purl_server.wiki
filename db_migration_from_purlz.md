# Database Migration from PURLZ

Before implementing this PURL server we had been using the software 
[PURLZ](http://www.purlz.org/), which is no longer actively maintained.
The following SQL statements may be used to migrate the data from the old 
PURLZ database into our new database scheme.
Please keep in mind that this migration is tailored to the use cases
at out institution (e.g. only a subset of the PURL types is used 
and there are no user groups).

After copying the data all active users need to reset their passwords 
through the web application.


#### Copy users (but keep admin)
```
DELETE FROM purl_server.user WHERE id > 1;
INSERT INTO purl_server.user
    SELECT z_id, userid, '0000', NULL, admin, 
           fullname, affiliation,email, justification,
           created, lastmodified,
           (CASE WHEN created=lastmodified THEN 'CREATED'
              ELSE 'MODIFIED' END) as status
    FROM purlz.users WHERE z_id > 1;
```
#### Copy domains
```
DELETE FROM purl_server.domain WHERE true;
INSERT INTO purl_server.domain 
   SELECT z_id, d_id, NAME, '', created, lastmodified,'MODIFIED' FROM purlz.domains;
```
#### Copy domain user relation
```
DELETE FROM purl_server.domainuser WHERE TRUE;
INSERT INTO purl_server.domainuser
   SELECT z_id, d_id, w_id, TRUE, TRUE FROM purlz.domainwriters;
```
 
#### Copy PURLs
```
DELETE FROM purl_server.purl WHERE TRUE;
INSERT INTO purl_server.purl
    SELECT z_id, p_id,
        (SELECT d.z_id FROM purlz.domains d WHERE LOCATE(d.d_id, p.p_id) = 1) as domain_id,
        (CASE WHEN type='302' THEN 'FOUND_302' 
              WHEN type='partial' THEN 'PARTIAL_302'
              WHEN type='410' THEN 'GONE_410'
              ELSE NULL END) as type,
        target, 
        created,
        lastmodified,
        (CASE WHEN type='410' THEN 'DELETED' 
              WHEN created=lastmodified THEN 'CREATED'
              ELSE 'MODIFIED' END) as status
    FROM purlz.purls p;
```

#### Copy PURL history
** TODO: add user_id **

```
DELETE FROM purl_server.purlhistory WHERE TRUE;
INSERT INTO purl_server.purlhistory
  SELECT z_id, p_id,
     (CASE WHEN type='302' THEN 'FOUND_302' 
          WHEN type='partial' THEN 'PARTIAL_302'
          WHEN type='410' THEN 'GONE_410'
          ELSE NULL END) as type,
     target,
     modtime,
     (CASE WHEN type='410' THEN 'DELETED' 
           WHEN (SELECT COUNT(*) FROM purlz.purlhistory ph2 WHERE ph2.p_id = ph.p_id AND ph2.modtime < ph.modtime)=0 THEN 'CREATED'
           ELSE 'MODIFIED' END) as status
  FROM purlz.purlhistory ph;     
```

### Check for special cases:
```
SELECT * FROM purlz.purls WHERE status != 1;
SELECT * FROM purlz.purls WHERE type ='410';
```
