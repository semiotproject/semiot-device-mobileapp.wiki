Here we describe an extension of [CoRE Resource Directory](https://tools.ietf.org/html/draft-ietf-core-resource-directory) web interface to support caching CoAP responses of sleepy nodes. This specification doesn't change the original specification, but extend it in a backward-compatible way.

## Terminology

* Sleepy Node (SN)
* Resource Directory (RD), see [section 2](https://tools.ietf.org/html/draft-ietf-core-resource-directory-09#section-2) [CoRE Resource Directory].
* Resource Directory with Cache (RD-CACHE)

# Resource Directory Function Set

RD-CACHE extends the RD Function Set at the discovery, registration, registration update interfaces. And also specifies the cache interface.

## Discovery

The discovery interface of RD-CACHE is the same as for the original RD, but the Resource Type (`rt`) of the directory must be `core.rd-cache`.

## Registration

RD-CACHE extends the registration interface of RD in two ways. Firstly, in the absence of `con` variable the scheme of protocol, IP address and port of RD-CACHE MUST be assumed. Secondly, the success response, in addition to `Location` option (8), MUST include `Link` option (custom option number `41`) referring to the cache interface, described later. Example:

```
Req: POST coap://rd.example.com/rd?ep=node1
   Content-Format: 40
   Payload:
   </>,
   </temp>;rt="temperature"

   Res: 2.01 Created
   Location: /rd/4521
   Link: </rd-cache/4521>; rel="http://w3id.org/semiot/coap/rd-cache";
```
Relation type of the link (i.e. `http://w3id.org/semiot/coap/rd-cache`) says that this link referring to the cache interface of RD-CACHE.

## Registration Update

The success response MUST include the link option (41) referring to the cache interface similarly to the registration interface.

## Cache

The cache interface is needed to serve as a mirror of a SN. SN SHOULD issue `POST` requests to the interface to cache its responses to `GET` requests from clients.

The cache interface is specified as follows:

Interaction: SN -> RD-CACHE

Method: `POST`

URI Template: `/{+cache-location}{+cache-path}`

URI Template Variables:
* `+cache-location` := This is the `Link` target URI returned by RD-CACHE as a result of a successful earlier registration.
* `+cache-path` := a path on SN whose response to a `GET` request should be cached. If the path on RD-CACHE doesn't exist then it should be created.

Content-Format: any (optional)

The following response codes are defined for this interface:

Success: 2.04 "Changed" or 204 "No Content" if the cache was successfully written.

The following example shows an SN creating or updating at RD-CACHE the cache of the response to a GET request:
```
Req: POST /rd-cache/4521/temp
Payload:
  {"value": 24.1, "unit": "CEL"}
```
```
Res: 2.04 Changed
```

RD-CACHE MUST record the payload and all the options of the request to repeat them on `GET` requests from clients.

# RD Lookup Function Set

RD-CACHE doesn't extend the lookup interface, but the idea is that instead of returning the links to an SN RD-CACHE will return links to the cache interface.

# TODO:

* Describe the way lifetime variable is used in RD-CACHE
* Describe a short-hand number for Link option (41)