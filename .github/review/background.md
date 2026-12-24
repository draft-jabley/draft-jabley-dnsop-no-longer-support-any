draft-jabley-dnsop-no-longer-support-any-00 was submitted in August 2026
and discussed on the dnsop mailing list and at IETF 127. It is an
individual draft and has not been adopted. The text under review is a
substantial rewrite, intended to become -01, and has not been submitted.

In -00, all DNS servers were advised to respond to ANY queries with
RCODE=4 (NotImp). The new text gives different advice to recursive
resolvers and authoritative servers. The tests in the appendix were run
by Claude for this revision. Their results are reported as measured, but
how they are interpreted is open to review.

draft-sury-dnsop-rrsig-refused is separate work by other people on a
similar question. It is included for comparison, and the draft does not
cite it.

The parts of the documents that the draft relies on follow. They are
published text, for checking the draft against, and are not under
review. Documents that the draft cites but that are not here were left
out to save space.
