---

**_This is an Archived Page_**: _The following content has been ported from solidproject.org_

---

This page references vocabularies that are widely used, and that are likely to cover some aspects of your app:
- [Common vocabularies](#common) are all-purpose vocabularies solving everyday life issues (for app development)
- [Technical vocabularies](#technical) are vocabularies describing technical entities: HTTP messages, RSS feeds...
- [Core vocabularies](#core) are vocabularies used to build vocabularies.
- [Solid vocabularies](#solid) are vocabularies present in the Solid standard.

# <a id='common'/> Vocabularies solving common issues

These vocabularies have a general community support, and they address issues that are horizontal to many applications.

| Frequently Asked Questions | Relevant vocabularies |
|---|---|
|I want to talk about social interaction| [as](Common-Vocabularies#activity-streams-as) |
|I want to talk about licenses| [cc](Common-Vocabularies#creative-commons-cc) |
|I want to talk about documents' metadata (author, title, etc.)|[dc elements and terms](Common-Vocabularies#dublic-core-dc)|
|I want to talk about events| [as](Common-Vocabularies#activity-streams-as), [ical](Common-Vocabularies#ical) |
|I want to talk about people, communities and organizations| [foaf](Common-Vocabularies#friend-of-a-friend-foaf), [vcard](Common-Vocabularies#vcard-vc), [sioc](Common-Vocabularies#semantically-interlinked-online-communities-sioc) |
|I want to talk about places| [geonames](Common-Vocabularies#geonames), [wgs84](Common-Vocabularies#wgs84-coordinates-wgs84_pos)|
|I want to describe an online meeting | [meeting](Common-Vocabularies#meeting) |
|I want to talk about music | [mo](Common-Vocabularies#music-ontology-mo) |
|I want to describe things that are usually found on web pages| [schema](Common-Vocabularies#schemaorg-schema) |
|I want to talk about time and timezones |[time](Common-Vocabularies#time), [tzont](Common-Vocabularies#timezone-ontology-tzont)|
|I want to track issues and log events| [rlog](Common-Vocabularies#rdf-logger-rlog), [wf](Common-Vocabularies#workflow-and-issue-tracking-wf)|

# <a id='technical'/> Vocabularies describing technical elements

These vocabularies are tied to technical standard.

|Described element|Vocabulary|
---|---
|X509 Certificates|[cert](Vocabularies-describing-technical-standards#certx509-certificates-cert)|
|HTTP messages| [http](Vocabularies-describing-technical-standards#http)|
|HTTP headers| [httph](Vocabularies-describing-technical-standards#http-headers-httph)|
|Linked Data Platform| [ldp](Vocabularies-describing-technical-standards#linked-data-platform-ldp) |
|RSS feeds| [rss](Vocabularies-describing-technical-standards) |
|XML Schema| [xsd](Vocabularies-describing-technical-standards#xml-schema)|

# <a id='core'/> Core vocabularies

These vocabularies are used as building blocks to make the others.

- [Resource Description Framework (rdf)](Core-vocabularies-for-Linked-Data#-rdf)
- [RDF Schema (rdfs)](Core-vocabularies-for-Linked-Data#-rdfs)
- [Web Ontology Language (owl)](Core-vocabularies-for-Linked-Data#-owl)

# <a id='solid'/> Vocabularies essential to Solid

These vocabularies are the ones featured in the Solid standard.

- [Access Control List (acl)](Vocabularies-essential-to-solid#acl)
- [Linked Data Platform (ldp)](Vocabularies-describing-technical-standards)
- [Media types (mime)](Vocabularies-describing-technical-standards#mime)
- [Solid terms](Vocabularies-essential-to-solid#-solid-terms)
- [Workspace](Vocabularies-essential-to-solid#-workspace)
- [POSIX stat](Vocabularies-essential-to-solid#-posix)
- [User Interface (ui)](Vocabularies-essential-to-solid#-ui-and-forms)

Your application requires a vocabulary that you did not find on this page? Maybe it's out there somewhere. Next, we see how to [discover vocabularies](Discover-new-vocabularies).
