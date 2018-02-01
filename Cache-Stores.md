# Cache Validation
Each client should connect to the servers and then check local caches for content, if content is outdated then it should be updated or if servers are not responding the cache should be used.

# User State Chains
The state chain is a concatenated string or array of events and reduced state and should be stored in the users indexedDB or localStorage.