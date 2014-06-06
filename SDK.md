# SDKs
The SDKs (Software Development Kits) are meant to be a thin programming layer between the CIF API and your application. The SDK goal is to function using the minimum dependencies required to make a connection and provide data to/from your application and a cif-router.

If you would like to contribute to, or create a SDK in another language, see the [References](#references) section below for more ideas.

* [Perl](https://github.com/csirtgadgets/cif-sdk-perl/releases)
* [Python](https://github.com/csirtgadgets/cif-sdk-python/releases)

# Examples
## Ping
  ```bash
  cif -p -R 'https://localhost/api' -T 1234
  ```

## Search
  ```bash
  cif -q example.com
  cif -q 1.2.3.4
  cif -q peer/1.2.3.4
  cif -q countrycode/ru
  cif -q asn/1234
  ```

## Submit
  ```bash
  echo "{'observable':'example.com','tlp':'amber','confidence':'65','provider':'me@me.com'}" | cif -R 'https://localhost/api' -S -T 1234
  ```

# References
These are just references, none of these projects are in any way affiliated with the CSIRT Gadgets Foundation or the CIF project.

* [Splunk SDKs](https://github.com/splunk/?query=sdk)
* [PayPal SDKs](https://github.com/paypal?query=sdk)
* [ElasticSearch SDKs](https://github.com/elasticsearch/?query=lang)