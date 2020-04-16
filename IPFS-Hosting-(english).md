# About IPFS
The InterPlanetary File System (IPFS) is a globally distributed peer-to-peer file system.

It works by referencing to files using unique identifiers, a hash computed from the content of the file, and not by names. If several computers around the World share the same file, they will be using the same hash, and the user requesting the file will be able to download it from the closest servers.

[Learn more about IPFS](https://ipfs.io)

## Hosting of La Boîte à Dons
In the app, the metadata about the Causes (name, description, identity proof, wallet, website, wikipedia, social networks urls) are all stored in IPFS. The generated hash can only refer to this specific metadata and it is stored in the blockchain, to guarantee its immutability.
We then consider that, as long as the file is available on the IPFS Network (as long as at least 1 computer is sharing this file), its integrity is proven.

The frontend of La Boîte à Dons, which is the website you're currently browsing, is also stored on IPFS, making it faster to retrieve, resilient against censorship, and available as long as at least one node shares it.
The domain name is pointing to Cloudflare free IPFS gateway, but the exact same website is available by visiting the IPFS hash with any IPFS gateway, even one hosted locally.
The website is hosted on a [Textile Bucket](https://blog.textile.io/tag/buckets/), a service providing automatic IPFS hosting when pushing changes to the code repository, and replicated at least once with [Pinata](https://pinata.cloud/).

## Current IPFS Informations
```
CID v0: QmdRtc3qB5WbPcqCvaZ598X2thY3MteFPvXS2BcVZgmSFr
CID v1: bafybeihag3vxeicetgsgrlyqpacvwuvtlqhe4rums7fgcnmxko73qbtcwe
Gateways:
https://bafybeihag3vxeicetgsgrlyqpacvwuvtlqhe4rums7fgcnmxko73qbtcwe.cf-ipfs.com/
https://gateway.ipfs.io/ipfs/QmdRtc3qB5WbPcqCvaZ598X2thY3MteFPvXS2BcVZgmSFr
https://gateway.pinata.cloud/ipfs/QmdRtc3qB5WbPcqCvaZ598X2thY3MteFPvXS2BcVZgmSFr
```

## (Coming soon) Backing up La Boîte à Dons
When browsing the website, you run your own IPFS node in the browser and automatically pin the metadata files and the website code, effectively making the service more resilient and the website faster to load for everybody.
If you want to help other people access the website, simply keep it running, or pin the files in your own IPFS node.

