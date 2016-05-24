# Timestamps

CIF supports three separate timestamps per record or observation: (reporttime, lasttime, firsttime). A record should have at least one timestamp associated with it and could have up to three timestamps. 

## Definitions

### reporttime

This is the timestamp of when the record or observation was given to you. This is most commonly associated with data that does not have a timestamp. 

### lasttime

This is a machine generated timestamp of the last time the source observed the behavior. This would be the most recent timestamp found in machine generated logs where the host is leveraging clock synchronization (NTP). 

### firsttime

This is a machine generated timestamp of the first time the source observed the behavior. This would be the earliest timestamp found in machine generated logs where the host is leveraging clock synchronization (NTP). 

### Example

An information sharing partner may give you the following intelligence:

```
address      portlist  protocol  firsttime             lasttime              description
192.168.1.1  22        tcp       2016-06-18T00:00:00Z  2016-06-18T10:10:00Z  scanner
```

If you were to ingest this record into CIF at ```2016-06-18T12:00:00Z```, you could associate these three timestamps with this single observation: 

```
 firsttime: 2016-06-18T00:00:00Z
  lasttime: 2016-06-18T10:10:00Z
reporttime: 2016-06-18T12:00:00Z
```

## CIF-SMRT

hello world!

## Filtering Examples

hello world!