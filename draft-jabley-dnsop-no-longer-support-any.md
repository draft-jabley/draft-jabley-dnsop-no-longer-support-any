---
title: "Continuing to Reduce Support for ANY Queries in the DNS"
abbrev: "Reducing Support for ANY Queries"
category: std
updates: RFC 1034, RFC 1035, RFC 8482, RFC 8906

docname: draft-jabley-dnsop-no-longer-support-any-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dns
 - any
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "draft-jabley/draft-jabley-dnsop-no-longer-support-any"
  latest: "https://draft-jabley.github.io/draft-jabley-dnsop-no-longer-support-any/draft-jabley-dnsop-no-longer-support-any.html"

author:
 -
    fullname: "Joe Abley"
    organization: Cloudflare
    email: "jabley@cloudflare.com"
 -
    fullname: "Brian Haberman"
    organization: Fastly
    email: brian@innovationslab.net

normative:

informative:


--- abstract

The DNS specification from its earliest day supported a special
query type (QTYPE) ANY. The handling of queries with QTYPE=ANY is
observed to vary between implementations. Queries with QTYPE=ANY
are known to facilitate amplification that can be abused and used
by malicious actors to attack third parties, and minimally-sized
responses are often constructed in order to mitigate those security
risks.  While queries with QTYPE=ANY can be used for troubleshooting
in some cases, the substantial inconsistency in how such queries
are handled makes them at best an unreliable signal. This document
continues a careful and gradual process of dropping support for
QTYPE=ANY from the DNS.

This document updates RFC 1034, RFC 1035, RFC 8482 and RFC 8906.

--- middle

# Introduction

{{!RFC1034}} and {{!RFC1035}} define a special query type (QTYPE)
called "*" (type 255) which is commonly described in DNS implementations
using the keyword "ANY". The keyword "ANY" is also mentioned in
{{!RFC6895}}.

QTYPE 255 is described in {{!RFC1034}} section 3.7.1 as "matches
all RR types". Despite the superficial simplicity of this direction,
there are significant corner cases for which the specification is
ambiguous, especially where a query's QNAME corresponds to a
delegation (a case which the DNS Security Extensions {{?RFC9364}}
make more complicated, with authoritative data now published both
above and below the zone cut).

{{!RFC8482}} recognises that server operators have reasons to provide
minimal responses to queries with QTYPE=ANY ("ANY queries"), and
provides a number of allowable strategies that can be used. Mechanisms
described in {{!RFC8482}} have been broadly implemented with few
reported problems for end users. A consequence of that
experience is that it is now even harder to predict the type of
response any particular server might provide to an ANY query, and
consequently even more difficult to interpret the response.

This document continues the careful and gradual process of dropping
support for ANY queries from the DNS. It advises recursive resolvers
to stop sending and answering ANY queries, and authoritative servers to
keep giving minimal answers until that has happened. The reasons for
taking those steps in that order are described in {{notimp}}.


# Terminology

{::boilerplate bcp14-tagged}

This document assumes familiarity with DNS-specific terminology as
described in {{!RFC9499}}. In particular, the terms "stub resolver",
"recursive resolver", "authoritative server", "forwarder", "referral"
and "NODATA" are used as they are defined there.

This document uses the phrase "ANY query" to mean a query with
QTYPE=ANY and QCLASS=IN.


# Common Use, Risks and Benefits of ANY Queries

It is known that some useful and constructive uses of ANY queries
exist, despite their limitations. For example, ANY queries are
sometimes used to troubleshoot DNS problems, together with other
techniques and tools.

It is also possible that software exists that sends ANY queries and
expects a particular type of response, e.g. a response with a
particular RCODE, and that an abrupt change in server behaviour
might have negative consequences. Such scenarios do not seem
outlandish, and being able to adapt to such situations when they
come to light unexpectedly while remaining consistent with Internet
standards is important.

More critically, an ANY query has the ability to generate a response
that is significantly larger than the query itself, making it an
attractive tool for Distributed Denial-of-Service (DDoS) amplification
attacks. Such usage has led to significant concerns over the need
for ANY queries. ANY queries are not the only available way to
achieve amplification using the DNS, but are cheaper than some
alternatives since it can be easier to find large responses using
ANY than it is to discover specific (QNAME, QTYPE) tuples that
achieve the same effect.

Even when not used for attacks, processing ANY queries imposes an
unnecessary performance burden on authoritative servers.  Gathering
all records for a name is a complex operation in some DNS implementations
that can consume more CPU and memory than a query for a specific
type. The resulting large responses can also lead to UDP fragmentation
and costly fallbacks to TCP, increasing query latency.

ANY queries were a nice idea. However, the idea turns out to have
been under-specified. There is a great deal of variation in their
implementation and it is difficult to imagine new protocols
incorporating ANY queries since their treatment by servers is
extremely inconsistent. This document recognises {{!RFC8482}} as a
first step on a path towards deprecation of ANY queries, and provides
a second step in the same direction. The journey will continue.


# Updated Guidance on the Use of ANY Queries {#guidance}

## New Protocols

New protocols MUST NOT make use of ANY queries.

## Applications and Stub Resolvers

Applications and stub resolvers SHOULD NOT send ANY queries, and MUST
NOT rely upon any particular interpretation of a response to an ANY
query.

Diagnostic tools MAY send ANY queries for the purposes of
troubleshooting or gathering diagnostic information.

## Recursive Resolvers {#resolvers}

Recursive resolvers and forwarders MUST NOT send ANY queries to other
DNS servers, whether on their own behalf or in order to answer a query
received from a client.

Recursive resolvers and forwarders SHOULD respond to ANY queries with
RCODE=4 (NotImp) unless they have a specific local reason to respond
differently, such as a need to support clients that are known to depend
on ANY queries. In such circumstances they MAY respond using RRSets
that they already hold in their caches. If their caches hold no RRSets
for the QNAME, they SHOULD respond with RCODE=4 (NotImp). They MUST NOT
send a NODATA response unless they know that no RRSet of any type exists
at the QNAME, i.e. the QNAME matches an empty non-terminal.

If the query included an OPT RR {{!RFC6891}}, a response with RCODE=4
(NotImp) SHOULD include the Extended DNS Error {{!RFC8914}} INFO-CODE
21 (Not Supported), to distinguish a deliberate choice not to support
ANY queries from other kinds of failure.

## Authoritative Servers {#authoritative}

Authoritative servers SHOULD respond to ANY queries with a minimal
response as described in {{Section 4 of !RFC8482}}. They MAY instead
follow their interpretation of {{!RFC1034}} and {{!RFC1035}}, for
example for queries received over a transport other than UDP, as
described in {{Section 4.4 of !RFC8482}}.

Authoritative servers SHOULD NOT respond to ANY queries with RCODE=4
(NotImp), or with any other RCODE that they would not use in response
to a query for the same QNAME with a different QTYPE. Recursive
resolvers that do not follow the advice in {{resolvers}} can be
expected to repeat such queries, as described in {{notimp}}. This
advice might change in the future, once few recursive resolvers send
ANY queries.

Authoritative servers MUST NOT send a NODATA response to an ANY query
if any RRSet exists at the QNAME in the zone from which they are
answering. Such a response is indistinguishable
from the correct response for an empty non-terminal name, and a
resolver that caches it could conclude that no RRSets of any type
exist at that name.

Authoritative servers MUST respond to an ANY query for a name that has
been delegated to other servers with a referral, as they would for any
other data type, with glue as specified in {{!RFC9471}}. The minimal
responses described in {{!RFC8482}} do not apply to such names.

## Servers with Both Roles

A server that is both a recursive resolver and an authoritative server
follows the advice in {{authoritative}} for names in the zones for
which it is authoritative, and the advice in {{resolvers}} for all
others.

# Updates to Existing Specifications {#updates}

{{Section 3.7.1 of !RFC1034}} and {{Section 3.2.3 of !RFC1035}} define
QTYPE 255 as matching, or requesting, all records. {{Section 4.3.2 of
!RFC1034}} specifies how a server finds them. This document updates
those specifications such that recursive resolvers are no longer
expected to answer ANY queries. A recursive resolver that follows the
advice in {{resolvers}} sends its response without applying the
algorithm in {{Section 4.3.2 of !RFC1034}}. That algorithm is unchanged
for authoritative servers, other than as already updated by
{{!RFC8482}}.

{{Section 4 of !RFC8482}} describes optional behaviour for DNS
responders. This document recommends that behaviour for authoritative
servers and recommends a different response, RCODE=4 (NotImp), for
recursive resolvers. {{Section 5 of !RFC8482}} describes optional
behaviour for DNS initiators. This document adds the requirement that
recursive resolvers do not send ANY queries.

{{Sections 3.1.2 and 7 of !RFC8906}} allow RCODE=4 (NotImp) in response
to queries for unimplemented Meta-RR types, but not for other
unimplemented types. {{Section 3.1 of !RFC6895}} classifies ANY as a
QTYPE and not as a Meta-TYPE. This document updates {{!RFC8906}} to
allow RCODE=4 (NotImp) in response to ANY queries. {{guidance}}
describes which servers should make use of that. The treatment of other
QTYPEs is unchanged.

# Security Considerations

ANY queries are known to have been used to provide amplification
of source-spoofed DNS queries using UDP transport, as described in
{{?RFC5358}}. However, there are many other QTYPEs that provide
amplification potential when coupled with predictable QNAMEs, and
a reduction in support for ANY queries will not eliminate this
problem.

ANY queries can be expensive to process on some authoritative DNS
servers, and hence a volumetric attack against such a server with
QTYPE=ANY has the potential to consume more resources than an attack
that uses other QTYPEs. The minimal responses recommended for
authoritative servers in {{authoritative}} reduce that cost.

An authoritative server that responds to ANY queries with an error can
receive more queries as a result, since a recursive resolver might
repeat the query to every server for the zone and has no answer to
cache. An attacker could use this to increase the load on those
servers. The advice in {{authoritative}} avoids this.

A stub resolver that receives RCODE=4 (NotImp) might similarly repeat
the query to each of the recursive resolvers that it has been configured
to use. The number of extra queries is limited by the number of those
resolvers, and none of them result in queries to authoritative servers
if the resolvers follow the advice in {{resolvers}}.

ANY queries can be used to inspect the cache of a recursive server,
and this might provide insight into query patterns for users of
that recursive server; this ability might present privacy concerns
that are mitigated by the advice in {{resolvers}}.


# IANA Considerations

The IANA is directed to update the entry for type 255 in the "Resource
Record (RR) TYPEs" registry of the "Domain Name System (DNS)
Parameters" registry group to add this document to the list of
references, and to add the keyword "ANY" to the TYPE column in parentheses,
as in {{!RFC6895}}. This is an annotation, and not the assignment of a
new mnemonic. The updated entry is as follows:

| TYPE  | Value  | Meaning  | Reference  |
| ----  | -----  | -----    | -----      |
| * (ANY)  | 255    | A request for some or all records the server has available | {{!RFC1035}}{{!RFC6895}}{{!RFC8482}}[this document]  |

--- back

# Resolver Behaviour on Receiving NotImp {#notimp}

{{Section 3 of RFC8482}} describes an earlier proposal to use a new RCODE
to signal that ANY queries were not supported. It was not adopted
because resolvers that received an unknown RCODE would send the same
query to every authoritative server for the zone. This appendix
describes tests that show a similar effect with the existing RCODE=4
(NotImp), for two widely used recursive resolvers.

The tests were made in December 2026 using packaged versions of BIND
9 (9.18.39) and Unbound (1.19.2). Each resolver followed a delegation
from a test root zone to four authoritative servers, which all
responded to ANY queries in the same way. Neither resolver was
validating. Other settings that affect retries and caching were left at
their default values. A single ANY query was sent to each resolver, and
the ANY queries that it sent to the authoritative servers were counted.

| Authoritative response | BIND 9 | Unbound | RCODE sent to client |
| ---- | ---- | ---- | ---- |
| NotImp | 4 | 40 | SERVFAIL |
| Synthesised HINFO RRSet | 1 | 1 | NOERROR |
| Single existing RRSet (A) | 1 | 1 | NOERROR |
{: title="ANY queries sent upstream for one client query"}

When the response was NotImp, both resolvers tried all four servers.
BIND 9 sent one query to each. Unbound sent ten to each, half of them
without an OPT RR, all for the same QNAME. Neither resolver obtained an
answer to the ANY query that it could cache. When the client query was
repeated 1.5 seconds later, BIND 9 tried all four servers again, while
Unbound continued to respond with SERVFAIL for around five seconds
without sending any more queries. After that, Unbound responded with an A
RRSet, if it had one in its cache for the QNAME. If it did not, it
queried all four servers again.

When the response contained an RRSet, both resolvers answered repeated
queries from the cache.

Other resolvers, other versions and other configurations might behave
differently. These results are nevertheless enough to suggest that if
authoritative servers used NotImp today, the number of ANY queries they
receive from recursive resolvers would increase. A recursive resolver
that answers ANY queries with NotImp itself, without sending any queries,
does not cause this problem for authoritative servers. A stub resolver
that receives NotImp might repeat the query to the other recursive
resolvers that it has been configured to use, but there are usually few
of those. At least one large public recursive resolver already responds
in this way, and includes the Extended DNS Error recommended in
{{resolvers}}.

# Change History

This section is intended to be removed before publication.

## draft-jabley-dnsop-no-longer-support-any-01

Separated the guidance for new protocols, applications and stub
resolvers, recursive resolvers, and authoritative servers. Recursive
resolvers are now advised to stop sending ANY queries and to answer them
with NotImp. Authoritative servers are advised to keep using the
minimal responses in RFC 8482, and not to use NotImp or NODATA. Added an
appendix with test results that explain why.

Changed the advice on using ANY queries in new protocols from SHOULD NOT
to MUST NOT.

Described the changes made to each of the documents updated, and added
RFC 8906 to the list.

Removed the registration of a new Extended DNS Error code, since the
existing code 21 (Not Supported) is sufficient. Corrected the references
in the registry entry for type 255.

# Acknowledgments
{:numbered="false"}

Robert Edmonds asked how resolvers would react to NotImp, pointed out
the conflict with RFC 8906 and suggested separate guidance for each kind
of DNS software. Ondřej Surý suggested dealing with recursive resolvers
first, and explained why NODATA is not a safe response. Ray Bellis,
Shumon Huque, Evan Hunt, Michael Richardson and Andrew Sullivan also
provided helpful comments on the dnsop mailing list and at IETF 127.

This document was prepared with the help of two AI tools. Claude Code
(Claude Opus 5.6, Anthropic) was used to explore ideas, to research
prior work, to run the tests described in {{notimp}}, to check
statements about other documents and IANA registries, and to check the
document for internal consistency. Lumo (Lumo Max 2.0, Proton) was used
for an independent review of the document before submission. The text was
written and edited by the authors and by both tools, and it is difficult
to assess precisely how much each contributed. The authors reviewed the
final text and are responsible for its content.
