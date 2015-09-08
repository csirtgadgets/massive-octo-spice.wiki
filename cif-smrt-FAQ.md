Q1: How often does cif-smrt run?

A1: Hourly

***

Q2: Does cif-smrt download the same observation 24 times a day?

A2: No cif-smrt aggregates observations that are identical per day starting at 00:00. This is done using a journal of file hashes (/var/smrt/cache/*.log) where cif-smrt effectively hashes (sha1) a feed line as it’s pulled in to verify if cif-smrt has seen that line of text before. If cif-smrt has seen it, it ignores the entry. ([Reference](https://groups.google.com/forum/#!topic/ci-framework/o-Wv5Z6cRhI))
