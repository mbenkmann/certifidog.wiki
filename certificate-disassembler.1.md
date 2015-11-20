CERTIFICATE-DISASSEMBLER(1)
===========================

NAME
----
certificate-disassembler - Analyse X.509 certificates and create source for certificate-assembler


SYNOPSIS
--------
*certificate-disassembler* ['defs.asn1' '...'] 'inputfile.cert'

DESCRIPTION
-----------
*certificate-disassembler*(1) reads an X.509 certificate in PEM or DER format and writes to stdout a JSON representation of the certificate compatible with *certificate-assembler*(1).

You can pass additional ASN.1 definition files 'defs.asn1' '...' with special HINTS (see section below) to allow *certificate-disassembler*(1) to decode custom certificate extensions into high level structures. Otherwise custom extensions that *certificate-disassembler*(1) does not know will produce hex-encoded OCTET or BIT STRINGS.

HINTS
-----
foo

AUTHOR
------
Matthias S. Benkmann, <msb@winterdrache.de>


SEE ALSO
--------
**certificate-assembler**(1), **openssl**(1), **RFC 5280**, **RFC 5480**, **RFC 4055**
