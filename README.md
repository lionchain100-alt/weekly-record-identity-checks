# Weekly minutes need record identity before aggregation

This original standalone Python exercise checks a small weekly attendance ledger. It is useful when a CSV export contains more than one row per day: multiple intervals can be legitimate, but importing the very same record twice should not change a week unnoticed. Leon Reed maintains Calculator Toolkit. AI assisted the documentation; the synthetic fixtures and invariants were checked independently. No employee data or private application source is included.

## Choose a record key

Use an actual source record identifier when one exists. Do not use the date alone as the identifier: Monday can contain a morning and an afternoon interval. Do not discard matching durations merely because the numbers happen to be equal. Two separate days can legitimately contain 455 minutes. The small example deliberately makes record identity explicit instead of trying to infer duplicates from durations.

Monday has 225 and 245 minutes, Tuesday 210 and 245, Wednesday 200 and 235. Daily sums are 470, 455 and 435. The weekly invariant is 1,360 integer minutes, or 22 hours 40 minutes. The 22.67 decimal display is not the stored source quantity.

## Execute the checks

Save the following as `weekly_record_check.py` and run `python weekly_record_check.py`. It needs only Python and does not connect to any service. It rejects duplicate IDs, unknown minutes and Boolean values rather than treating those values as valid zero-minute work.

```python
def weekly(records):
    totals={}
    seen=set()
    for record_id, day, minutes in records:
        if record_id in seen: raise ValueError("Duplicate record ID")
        seen.add(record_id)
        if type(minutes) is not int or minutes < 0:
            raise ValueError("Unresolved or invalid minutes")
        totals[day]=totals.get(day,0)+minutes
    return totals,sum(totals.values())

rows=[("m-a","Mon",225),("m-b","Mon",245),("t-a","Tue",210),("t-b","Tue",245),("w-a","Wed",200),("w-b","Wed",235)]
assert weekly(rows)==({"Mon":470,"Tue":455,"Wed":435},1360)
assert weekly(list(reversed(rows)))==weekly(rows)
assert weekly([("x","Mon",0)])==({"Mon":0},0)
for bad in [rows+[rows[0]],[("x","Thu",None)],[("x","Thu",True)]]:
    try:weekly(bad)
    except ValueError:pass
    else:raise AssertionError("Unresolved or duplicate input accepted")
```

## Review before aggregating

This code assumes interval durations have already been checked. It does not pair raw punches, infer an overnight date, decide paid-break treatment or establish overtime. Resolve those inputs before constructing the rows. A source correction should keep an audit note; replacing an existing record differs from appending another copy of it.

I maintain a [weekly timesheet calculator](https://calculator-toolkit.com/timesheet-calculator/) for a separate browser workflow. The complete example above works without that tool. Compare totals using the same complete intervals and retain the minute column for review, rather than reconstructing work from a rounded decimal.

## Limits and reuse

The sample models three invented days and makes no payroll, employment-law or tax claim. The original code and text may be reused under MIT terms, copyright 2026 Leon Reed. A production importer needs stronger source identity, date/time-zone handling, change history and explicit validation suited to its real records.
