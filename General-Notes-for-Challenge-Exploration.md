## Intuition
* More and more data is stored through third party storage services without necessarily taking into consideration the trust of that service or how it protects that data
* Data at rest has become more and more a risk when left unencrypted due to increasing number of network compromises
## Ideas
* Compare encrypted DB proxy performance to a non-ecrypted (non-proxy) database with the same data and database

## Insights
* **Homomorphic Encryption**: A crypto system that allows computations to be performed on data without decrypting it.
* **Partial Homomorphic Encryption **

## References
https://css.csail.mit.edu/cryptdb/
* Google's implementation of an encrypted db
   * https://github.com/google/encrypted-bigquery-client
* IBM's Homomorphic Encryption Implementation
   * https://github.com/shaih/HElib