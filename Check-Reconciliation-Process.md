# Steps:

## 1) Janet uploads the CSV file from the bank.

https://www.carthage.edu/djczech/reconciliation/cheque/data/

## We munge the CSV file and import the data into ccreconjb_rec table.

6/24/2015,Check Paid,$2.75 ,920,253547,",062315174,800,,"

"jbcleard_date", "jbaccount", "jbamount", "jbankref", "jbchkno","jbpayee"

jbimprt_date(operator entered) 

> `INSERT INTO ccreconjb_rec`
>    `(jbimprt_date, jbstatus_date, jbchkno, jbchknolnk, jbstatus,`
>     `jbaction, jbaccount, jbamount, jbamountlnk, jbpayee)`
> `VALUES`
>     `("2015-06-30","2015-06-24","253547","253547","I","","920","2.75","2.75","2015_06_30")`

### MS Access Code:

[Enter Import Batch Date (mm/dd/yyyy):] AS btchdate,

import_cache.jbcleard_date,
import_cache.jbchkno,
import_cache.jbchkno,
"I",
"",
import_cache.jbankref,
import_cache.jbamount,
import_cache.jbamount,
CStr(Year(btchdate)) || "_" ||
  CStr(Format(Month(btchdate),"00")) || "_" ||
  CStr(Format(Day(btchdate),"00")) || "  " || Trim(jbpayee)

### Python:

`# the uploaded CSV file`
`bank_data = form.cleaned_data['bank_data']`

`fieldnames = (`
    `"jbaccount","jbchkno","jbaction","jbamount","jbissue_date",`
    `"jbpostd_dat","jbstatus","jbstatus_date","jbpayee"`
`)`

`# read the CSV file`
`reader = csv.DictReader(bank_data, fieldnames)`

`fmt = "%m/%d/%Y"`
`for r in reader:`
    `try:`
        `jbissue_date = datetime.strptime(r["jbissue_date"], fmt)`
    `except:`
        `jbissue_date = ""`

    `try:`
        `jbstatus_date = datetime.strptime(r["jbstatus_date"], fmt)`
    `except:`
        `jbstatus_date = ""`

    `try:`
        `jbamount = float(r["jbamount"][1:])`
    `except:`
        `jbamount = 0`

    `cheque = Cheque(`
        `jbchkno=r["jbchkno"],jbchknolnk=r["jbchkno"],`
        `jbstatus_date=jbstatus_date, jbstatus=r["jbstatus"],`
        `jbaction=jbaction, jbaccount=r["jbaccount"],`
        `jbamount=jbamount, jbamountlnk=jbamount,`
        `jbissue_date=jbissue_date,`
        `jbpostd_dat=r["jbpostd_dat"], jbpayee=r["jbpayee"]`
    `)`
    `# insert the data`
    `session.add(cheque)`
    `session.commit()`

## 2) Populate temp tables.

    `DROP TABLE tmp_voida;`
    `DROP TABLE tmp_voidb;`

`SELECT`
    `gltr_rec.gltr_no gltr_noa, gle_rec.jrnl_ref, gle_rec.doc_id as cknodoc_ida,`
    `gle_rec.doc_no as cknodoc_noa, gltr_rec.subs, gltr_rec.stat, gltr_rec.recon_stat`
`FROM`
    `vch_rec, gle_rec, gltr_rec`
`WHERE gle_rec.jrnl_ref = 'CK'`
    `AND vch_rec.amt_type = 'ACT'`
    `AND gle_rec.ctgry = 'VOID'`
    `AND gle_rec.jrnl_ref = vch_rec.vch_ref`
    `AND gle_rec.jrnl_no = vch_rec.jrnl_no`
    `AND gle_rec.jrnl_ref = gltr_rec.jrnl_ref`
    `AND gle_rec.jrnl_no = gltr_rec.jrnl_no`
    `AND gle_rec.gle_no = gltr_rec.ent_no`
    `AND gltr_rec.stat IN('P','xV')`
    `AND gltr_rec.recon_stat = 'O'`
`ORDER BY`
    `cknodoc_noa					`
`INTO TEMP`
    `tmp_voida`
`WITH NO LOG;`

`SELECT`
    `gle_rec.doc_id cknodoc_idb, gltr_rec.gltr_no as gltr_nob, gle_rec.jrnl_ref,`
    `gle_rec.jrnl_no, gle_rec.descr GLEdescr, gle_rec.doc_no as cknodoc_nob,`
    `gle_rec.ctgry, gltr_rec.amt, gltr_rec.recon_stat `
`FROM`
    `vch_rec, gle_rec, gltr_rec, tmp_voida`
`WHERE gle_rec.jrnl_ref = 'CK'`
    `AND vch_rec.amt_type = 'ACT'`
    `AND gle_rec.jrnl_ref = vch_rec.vch_ref`
    `AND gle_rec.jrnl_no = vch_rec.jrnl_no`
    `AND gle_rec.jrnl_ref = gltr_rec.jrnl_ref`
    `AND gle_rec.jrnl_no = gltr_rec.jrnl_no`
    `AND gle_rec.gle_no = gltr_rec.ent_no`
    `AND gltr_rec.stat IN('P','xV')`
    `AND gltr_rec.recon_stat = 'O'`
    `AND tmp_voida.cknodoc_noa = gle_rec.doc_no`
    `AND tmp_voida.cknodoc_ida = gle_rec.doc_id`
    `AND tmp_voida.subs = gltr_rec.subs`
    `AND tmp_voida.stat = gltr_rec.stat`
    `AND tmp_voida.recon_stat = gltr_rec.recon_stat`
`ORDER BY`
    `cknodoc_nob					`
`INTO TEMP`
    `tmp_voidb`
`WITH NO LOG;`

## 3) Create CSV file and send to business office.

`SELECT`
    `*`
`FROM`
    `tmp_voidb`
`ORDER BY`
    `cknodoc_nob, gltr_nob;`

## 4) Set reconciliation status to ‘r’

`UPDATE`
    `gltr_rec`
`SET`
    `gltr_rec.recon_stat = 'r'`
`WHERE`
    `gltr_rec.gltr_no`
`IN  (`
        `SELECT`
            `tmp_voidb.gltr_nob`
        `FROM`
            `tmp_voidb    `
        `WHERE`
**            `tmp_voidb.gltr_nob = 1234567`**
    **`)`**
**`AND`**
    **`gltr_rec.gltr_no = 1234567`**
`AND`
    `gltr_rec.recon_stat = 'O';`

## 5) Find the DUP CheckNos and update as ‘s’uspicious

`DROP TABLE tmp_maxbtchdate;`
`DROP TABLE tmp_DupCkNos;`
`DROP TABLE tmp_4updtstatus;`

**OJO: I don’t think we need this bit in python code since we can store the import date in memory rather than in a temporary table**

`SELECT`
    `Min(ccreconjb_rec.jbimprt_date) AS crrntbatchdate`
`FROM`
    `ccreconjb_rec`
`WHERE`
    `DATE(jbimprt_date) >= DATE('15-6-1')`
`INTO TEMP`
    `tmp_maxbtchdate`
`WITH NO LOG;`

`SELECT`
    `ccreconjb_rec.jbchkno, tmp_maxbtchdate.crrntbatchdate, `
    `Max(ccreconjb_rec.jbimprt_date) AS maxbatchdate, `
    `Min(ccreconjb_rec.jbimprt_date) AS minbatchdate, `
    `Count(ccreconjb_rec.jbseqno) AS countofjbseqno`
`FROM`
    `ccreconjb_rec, tmp_maxbtchdate`
`WHERE`
    `DATE(ccreconjb_rec.jbimprt_date) >= DATE('15-6-1')`
`GROUP BY`
    `ccreconjb_rec.jbchkno, tmp_maxbtchdate.crrntbatchdate`
`HAVING`
    `Count(ccreconjb_rec.jbseqno) > 1`
`INTO TEMP`
    `tmp_dupcknos`
`WITH NO LOG;`

`SELECT`
    `ccreconjb_rec.jbseqno, ccreconjb_rec.jbchkno, ccreconjb_rec.jbchknolnk,`
    `ccreconjb_rec.jbimprt_date,ccreconjb_rec.jbstatus, ccreconjb_rec.jbaction,`
    `ccreconjb_rec.jbaccount, ccreconjb_rec.jbamount, ccreconjb_rec.jbamountlnk,`
    `ccreconjb_rec.jbstatus_date, `
    `tmp_dupcknos.crrntbatchdate, tmp_dupcknos.maxbatchdate, `
    `tmp_dupcknos.minbatchdate, tmp_dupcknos.countofjbseqno`
`FROM`
    `ccreconjb_rec, tmp_dupcknos`
`WHERE`
    `DATE(ccreconjb_rec.jbimprt_date) >= DATE('15-6-1')`
`AND`
    `ccreconjb_rec.jbchkno = tmp_dupcknos.jbchkno`
`AND`
    `ccreconjb_rec.jbstatus = 'I'`
`ORDER BY`
    `ccreconjb_rec.jbchkno, ccreconjb_rec.jbseqno`
`INTO TEMP`
    `tmp_4updtstatus`
`WITH NO LOG;`

`UPDATE`
    `ccreconjb_rec`
`SET`
    `ccreconjb_rec.jbstatus = 's'`
`WHERE`
    `ccreconjb_rec.jbseqno`
`IN  (`
        `SELECT`
            `tmp_4updtstatus.jbseqno`
        `FROM`
            `tmp_4updtstatus    `
    `)`
`AND`
    `ccreconjb_rec.jbstatus = 'I';`

## 6) send the results to business office

`SELECT`
    `*`
`FROM`
    `tmp_4updtstatus`
`ORDER BY`
    `jbchkno, jbseqno`

## 7) send the results to business office

`SELECT`
    `ccreconjb_rec.jbseqno, ccreconjb_rec.jbchkno, ccreconjb_rec.jbchknolnk,`
    `ccreconjb_rec.jbimprt_date,ccreconjb_rec.jbstatus, ccreconjb_rec.jbaction,`
    `ccreconjb_rec.jbaccount, ccreconjb_rec.jbamount, ccreconjb_rec.jbamountlnk,`
    `ccreconjb_rec.jbstatus_date, `
    `tmp_dupcknos.crrntbatchdate, tmp_dupcknos.maxbatchdate, `
    `tmp_dupcknos.minbatchdate, tmp_dupcknos.countofjbseqno`
`FROM`
    `ccreconjb_rec, tmp_dupcknos`
`WHERE`
    `DATE(ccreconjb_rec.jbimprt_date) >= DATE('15-6-1')`
`AND`
    `ccreconjb_rec.jbchkno = tmp_dupcknos.jbchkno`
`ORDER BY`
    `ccreconjb_rec.jbchkno, ccreconjb_rec.jbseqno`  

## 8) Find the cleared CheckNos and update gltr_rec as ‘r’econciled and ccreconjb_rec as ‘ar’ (auto-reconciled)

`DROP TABLE tmp_reconupdta; `

`SELECT`
    `ccreconjb_rec.jbimprt_date, ccreconjb_rec.jbseqno, ccreconjb_rec.jbchkno,`
    `ccreconjb_rec.jbchknolnk,`
    `ccreconjb_rec.jbstatus, ccreconjb_rec.jbaction, ccreconjb_rec.jbamount, `
    `ccreconjb_rec.jbamountlnk,`
    `ccreconjb_rec.jbaccount, ccreconjb_rec.jbstatus_date,  ccreconjb_rec.jbpayee,`
    `gltr_rec.gltr_no, gle_rec.jrnl_ref, gle_rec.jrnl_no, gle_rec.doc_id cknodoc_id, gltr_rec.amt,`
    `gle_rec.doc_no cknodoc_no, gltr_rec.subs, gltr_rec.stat, gltr_rec.recon_stat`
`FROM`
    `vch_rec, gle_rec, gltr_rec, ccreconjb_rec`
`WHERE`
    `gle_rec.jrnl_ref = 'CK'`
`AND`
    `vch_rec.amt_type = 'ACT'`
`AND`
    `gle_rec.ctgry = 'CHK'`
`AND`
    `gle_rec.jrnl_ref = vch_rec.vch_ref`
`AND`
    `gle_rec.jrnl_no = vch_rec.jrnl_no`
`AND`
    `gle_rec.jrnl_ref = gltr_rec.jrnl_ref`
`AND`
    `gle_rec.jrnl_no = gltr_rec.jrnl_no`
`AND`
    `gle_rec.gle_no = gltr_rec.ent_no`
`AND`
    `gltr_rec.stat IN('P','xV')`
`AND`
    `DATE(ccreconjb_rec.jbimprt_date) >= DATE('15-6-1')`
`AND`
    `ccreconjb_rec.jbchknolnk = gle_rec.doc_no`
`AND`
    `ccreconjb_rec.jbamountlnk = gltr_rec.amt`
`AND`
    `ccreconjb_rec.jbstatus NOT IN("s","ar","er","mr")`
`AND`
    `gltr_rec.recon_stat NOT IN("r","v")`
`ORDER BY`
    `gle_rec.doc_no					`
`INTO TEMP`
    `tmp_reconupdta`
`WITH NO LOG;`

`UPDATE`
    `gltr_rec`
`SET`
    `gltr_rec.recon_stat = 'r'`
`WHERE`
    `gltr_rec.gltr_no`
    `IN (`
        `SELECT`
            `tmp_reconupdta.gltr_no`
        `FROM`
            `tmp_reconupdta    `
    `)`
`AND`
    `gltr_rec.recon_stat = 'O'; `
  
`UPDATE`
    `ccreconjb_rec`
`SET`
    `ccreconjb_rec.jbstatus = 'ar'`
`WHERE`
    `ccreconjb_rec.jbseqno`
`IN  (`
        `SELECT`
            `tmp_reconupdta.jbseqno`
        `FROM`
            `tmp_reconupdta    `
    `)`
`AND`
    `ccreconjb_rec.jbstatus = 'I';`

## 10) send the results to business office

`    SELECT`
        `*`
    `FROM`
        `tmp_reconupdta `
    `ORDER BY`
        `tmp_reconupdta.cknodoc_no;`
