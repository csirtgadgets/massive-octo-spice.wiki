# SDKs
The SDKs (Software Development Kits) are meant to be a thin programming layer between the CIF API and your application. The SDK goal is to function using the minimum dependencies required to make a connection and provide data to/from your application and a cif-router.

If you would like to contribute to, or create a SDK in another language, see the [References](#references) section below for more ideas.

* [Perl](https://github.com/csirtgadgets/cif-sdk-perl)
* [Python](https://github.com/csirtgadgets/cif-sdk-python)
* [Ruby](https://github.com/csirtgadgets/rb-cif-sdk)
* [Javascript](https://github.com/csirtgadgets/js-cif-sdk)

# Examples
## Ping
  ```bash
  $ cif -p --remote 'https://localhost' --token 1234
  $ cif -p --no-verify-ssl --remote 'https://localhost' --token 1234
  ```

## Search
  ```bash
  $ cif -q example.com
  $ cif -q 1.2.3.4
  ```

## Submit
 ```bash
echo '{"observable":"example.com","tlp":"amber","confidence":"85","tags":"malware","provider":"me.com","group":"everyone"}' | /usr/local/bin/cif --no-verify-ssl --remote 'https://localhost' -s --token 1234...
 ```

# Sample Config [YAML]
```yaml
# ~/.cif.yml
client:
  remote: https://localhost
  token: 1234
  no_verify_ssl: true
```

# References
These are just references, none of these projects are in any way affiliated with the CSIRT Gadgets Foundation or the CIF project.

* [Splunk SDKs](https://github.com/splunk/?query=sdk)
* [PayPal SDKs](https://github.com/paypal?query=sdk)
* [ElasticSearch SDKs](https://github.com/elasticsearch/?query=lang)