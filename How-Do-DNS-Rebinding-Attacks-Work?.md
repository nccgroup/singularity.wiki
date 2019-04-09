DNS rebinding changes the IP address of an attacker controlled machine name to the IP address of a target application, bypassing the [same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) and thus allowing the browser to make arbitrary requests to the target application and read their responses. 
The Singularity DNS server is responding with short time to live (TTL) records,
minimizing the time the response is cached.
When the victim browses to the Singularity manager interface, the Singularity's
DNS server first responds with the IP address of Singularity itself where the
client-side code (payload) is hosted.
When the DNS record times out, the Singularity DNS server responds with the IP
address of the target host (e.g. 127.0.0.1) and the victim's browser can access
the target application, circumventing the browser's same-origin policy.

It is also possible to trigger DNS rebinding before a cached DNS record expires, depending of the target platform and using a combination of techniques that are described in later sections.
