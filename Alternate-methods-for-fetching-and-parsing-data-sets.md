CIF ships with a utility named [cif-smrt](https://github.com/csirtgadgets/massive-octo-spice/wiki/ParsingFeeds#cif-smrt-usage-documentation) to [fetch and parse](https://github.com/csirtgadgets/massive-octo-spice/wiki/ParsingFeeds) threat intelligence feeds. There will be times when cif-smrt does not have the features or capabilities that is needed to fetch or normalize the data appropriately. Here are a few alternate solutions for those scenarios.

### Script + cif-smrt

You can create a BASH, Python or Perl script to fetch, normalize (if needed) and write the file to the local file system. You can place this script in /etc/cron.hourly or /etc/cron.daily and write the file locally (e.g. /var/spool/cif/data.csv). You would then create a cif-smrt configuration file and put the local file in the remote parameter (e.g. remote: /var/spool/cif/data.csv).

### Script + API

cif-smrt is a tool that fetches, parses and injects data to CIF using the [CIF API](https://github.com/csirtgadgets/massive-octo-spice/wiki/API). You can just as easily leverage the API to ingest data into CIF. Here are two example projects that demonstrate how to do this: [py-cifapwg](https://github.com/csirtgadgets/py-cifapwg) and [py-cifcleanmx](https://github.com/csirtgadgets/py-cifcleanmx)

