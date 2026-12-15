---
title: Specification Required Sub-Policies
abbrev:
docname: draft-ietf-ianabis-spec-reqd-latest
date: draft-ietf-ianabis-spec-reqd-date
category: bcp

ipr: trust200902
keyword: Internet-Draft

stand_alone: yes
smart_quotes: no
pi: [toc, tocindent, sortrefs, symrefs, strict, compact, comments, inline]

venue:
  home: "https://mnot.github.io/ianabis-spec-reqd/"

author:
 -
    ins: M. Nottingham
    name: Mark Nottingham
    organization:
    postal:
      - Melbourne
    country: Australia
    email: mnot@mnot.net
    uri: https://mnot.net/


--- abstract

This document defines sub-policies that refine the Specification Required registry policy in RFC 8126. The are opt-in for new and existing registries.

--- middle


# Introduction

{{Section 4.6 of !I-D.ietf-ianabis-rfc8126bis}} currently defines Specification Required as:

> For the Specification Required policy, review and approval by a designated expert (see Section 5) is required, and the values and their meanings must be documented in a permanent and readily available public specification, in sufficient detail so that interoperability between independent implementations is possible. This policy is the same as Expert Review, with the additional requirement of a formal public specification. In addition to the normal review of such a request, the designated expert will review the public specification and evaluate whether it is sufficiently stable and permanent, and sufficiently clear and technically sound to allow interoperable implementations.
>
> The intention behind "permanent and readily available" is that a document can reasonably be expected to be findable and retrievable long after IANA assignment of the requested value. Publication of an RFC is an ideal means of achieving this requirement, but Specification Required is intended to also cover the case of a document published outside of the RFC path, including informal documentation.

{{Section 4.6.1 of I-D.ietf-ianabis-rfc8126bis}} goes on to enumerate common issues encountered in use of Specification Required, including use of Internet-Drafts as the citation, purchase-only specifications, and citing non-IETF standards.

While this text offers improved clarity over the currently in-force guidance, it does not address specifications that are defined outside formal standards processes. In some registries, it is increasingly common for registration requests to come from Open Source projects, community groups and non-profits, and motivated individuals.

At the same time, "permanent and readily available" is now arguably achievable for even the most ephemeral resource, thanks to cheap perpetual Web hosting (e.g., on GitHub) and archiving services (such as archive.org).

{{subpolicies}} defines sub-policies of the Specification Required policy, suitable for adoption by new and existing registries; see {{adopt}}. A registry can also apply different sub-policies to different parts of its name space; see {{combine}}.

## Notational Conventions

{::boilerplate bcp14-tagged}

# Adopting a Sub-Policy {#adopt}

For a sub-policy to take effect, a given registry needs to opt into its use; there is no default sub-policy, as existing registries may have already established relevant practices. Sub-policies are only intended for use with a registry whose defined policy is Specification Required {{I-D.ietf-ianabis-rfc8126bis}}.

Newly defined registries can specify a sub-policy in the establishing document.

Existing registries can adopt a sub-policy through a recorded IESG action. Typically, this will be coordinated with at least the relevant Expert(s).


# Common Requirements {#common}

This section applies to registrations under any of the sub-policies in {{subpolicies}}. The Expert(s) can refuse a registration on any of these grounds, even where the cited specification qualifies under the applicable sub-policy.

If there is guidance in the document(s) establishing the registry regarding what the purpose or appropriate use of the registry is, a registration request MUST comply with it, in the judgement of the Expert(s).

Unless the document(s) establishing the registry provide otherwise, a registration request MUST come from the change controller of the cited specification, or from a party acting on its behalf.

{{Section 4.6 of I-D.ietf-ianabis-rfc8126bis}} requires a request's specification to be "permanent and readily available." To qualify, a specification MUST be freely available to the public, except as provided in {{sp-standards}}, and SHOULD NOT be able to be made or kept unavailable by the action or inaction of a single person. This precludes, for example, personal Web sites and personal GitHub repositories as suitable specification references, but MAY permit those operated by groups of people. Note that this requirement only applies to provision of the specification, not authorship.

A reference MUST also be stable: changes to the content at the cited reference MUST be backwards compatible, meaning that implementations conforming to the earlier text continue to interoperate. A reference to a moving target, such as an unversioned "latest" document or the head of a repository branch, qualifies only if the specification states that commitment.

{{Section 4.6 of I-D.ietf-ianabis-rfc8126bis}} also requires a request's specification to be "in sufficient detail so that interoperability between independent implementations is possible." The Expert(s) determine this on a case-by-case basis, using any guidance available in the document(s) establishing the registry.

When the sub-policy is adopted ({{adopt}}) additional guidance and criteria for managing the name space of the registry can be defined.


# Specification Required Sub-Policies {#subpolicies}

## Specification Required (Standards) {#sp-standards}

The "Standards" sub-policy of Specification Required adds a requirement that the cited specification(s) MUST be under the control of and published by an organization listed in the "IESG-Recognized Standards-Related Organizations" registry described in {{Section 3.2 of !I-D.ietf-ianabis-rfc7120bis}}.

This sub-policy is appropriate for managing extension points that require careful coordination and thoughtful design, at the potential expense of completeness (due to unauthorised use).

It explicitly precludes registrations using Internet-Drafts as the basis of a registration. However, IETF efforts are still eligible for early allocation, per {{I-D.ietf-ianabis-rfc7120bis}}.

Likewise, specifications from recognized organizations do not qualify for registration until they have completed the relevant approval processes in those organizations. However, preliminary and in-progress specifications might qualify for early allocation, per {{I-D.ietf-ianabis-rfc7120bis}}.

Organizations that appear in the "IESG-Recognized Standards-Related Organizations" registry are assumed to have met the "permanent and readily available" requirement for the purposes of this sub-policy, even if they charge for access to the specification. However, such organizations MUST provide a free copy to the Expert(s) for review.

When this sub-policy is adopted ({{adopt}}), the standards-related organisations eligible for registration MAY be narrowed.

Exceptionally, an Expert MAY refuse a registration from an organisation that they deem to lack authority for the purpose of the registry. Like all Expert decisions, this can be appealed to the IESG.

Registrations under this sub-policy are also subject to {{common}}.

## Specification Required (Community) {#sp-community}

The "Community" sub-policy of Specification Required adds a requirement that the cited specification(s) MUST either qualify under the Standards sub-policy ({{sp-standards}}), or in the opinion of the Expert(s) be the product of a community effort (a "community specification"), as evidenced by the indicators below.

This sub-policy is appropriate for managing extension points that are widely used, but that require adoption by many parties to be valuable. For example, many Well-Known URIs {{?RFC8615}} can be trivially implemented on deployed Web sites, but only provide value when there is a community that deploys and uses them across many sites.

The Expert(s) SHOULD consider the following indicators when determining whether a specification is the product of a community effort:

   *  The specification is developed in a process that is open to participation, with a public record of its discussion
   *  Change control over the specification is held by a group or organization, rather than by an individual
   *  The specification is versioned, and changes to it are published rather than made silently
   *  The specification is not tied to or heavily associated with one implementation
   *  There is evidence of broad adoption or implementer interest beyond the specification's authors
   *  There are multiple interoperable implementations of the specification or such implementations are likely to emerge
   *  Other specifications or projects normatively reference the specification

Taken together, these indicators are evidence that a community effort stands behind the specification. No single one is required, and the list is not exhaustive.

A specification need not already be deployed to qualify. In many registries implementation does not begin until a value has been assigned, so the absence of adoption is not by itself grounds for refusal. Equally, the Expert(s) can refuse a registration where the specification has not had enough review for its quality or its fit to the registry to be judged, even when every indicator above is present.

Community specifications are not eligible for early allocation. Early allocation presumes a process that will conclude and a body accountable for the request, so that an allocation can later be confirmed or reclaimed. A community effort supplies neither, so an allocation granted on that basis would be permanent from the moment it was made.

Registrations under this sub-policy are also subject to {{common}}.


## Specification Required (Permissive) {#sp-permissive}

The "Permissive" sub-policy of Specification Required explicitly allows registration of a specification, regardless of who publishes it, provided that it meets the requirements of {{Section 4.6 of I-D.ietf-ianabis-rfc8126bis}} and {{common}}. Specifications published in the following ways can qualify, among others:

* Archived Internet-Drafts
* GitHub repositories and similar data stores
* Publicly available archive services

This sub-policy is appropriate for extension points that want to encourage prolific registration, but still require an Expert to vet registration requests.

When this sub-policy is in effect, only registrations that qualify under the Standards sub-policy ({{sp-standards}}) are eligible for early allocation.

Registrations under this sub-policy are also subject to {{common}}.


# Using Sub-Policies in Combination {#combine}

This section is advisory; it does not define another sub-policy.

When a registry's values are human-readable, several problems can emerge, because some are more valuable than others. A short or common value, once registered for a narrow purpose, is unavailable to everyone else. Desirable values also attract land rushes, because registrants have an incentive to grab them early, whether or not they have a use for them yet. And a generic value sounds official, so a narrow use can borrow authority from the name alone. A single sub-policy is often inadequate to address these problems, and places additional pressure on the Expert(s).

A registry can avoid relying on a single sub-policy by dividing its name space into parts, each with its own policy, where the part is evident from the value itself (through a prefix, say, or its place in a hierarchy). Values with no marker are subject to the strictest policy, typically Standards ({{sp-standards}}), so that a bare value tells readers it was held to that policy. Prefixed parts can then use Community ({{sp-community}}), Permissive ({{sp-permissive}}), or a policy outside this document, with the prefix scoping each value to its registrant so that it does not consume a generic name. Media type registration trees {{?RFC6838}} are an example of this approach.

For example, a registry might apply Standards to unprefixed values, Community to values prefixed with "community.", and Expert Review to values prefixed with "vendor.", disallowing Permissive registrations altogether.

A document or IESG action that divides a registry in this way needs to specify:

* How the part a value belongs to is recognised (for example, the prefix, and the syntax allowed after it)
* The policy that applies to each part, and any part that is closed to registration
* Whether a registrant can later register the equivalent value in another part (for example, without its prefix once the specification is standardised), and what happens to the original registration


# IANA Considerations

When a registry has a defined sub-policy, IANA should record it in the registry's "Registration Procedure(s)" field, along with a reference to the document or IESG determination that established it.

# Security Considerations

The security considerations of {{I-D.ietf-ianabis-rfc8126bis}} apply.

--- back

