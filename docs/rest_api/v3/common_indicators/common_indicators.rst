=================
Common Indicators
=================

An Indicator represents an atomic piece of information that has some intelligence value within ThreatConnect's `Diamond Model <https://knowledge.threatconnect.com/docs/the-diamond-model>`_. Indicators are unique within an owner (e.g., an Organization can have only one copy of the Host Indicator **bad.com**), but the same Indicator can exist independently across every Organization, Community, and Source you have access to.

You can use the ThreatConnect v3 API to retrieve deduplicated (i.e., common) Indicators, allowing you to retrieve a paginated list where each Indicator appears once, along with every owner you have access to where a copy of the Indicator exists.

For more information on the ``/v3/commonIndicators`` API endpoint, see the following documentation in the ThreatConnect Developer Hub:

- `Common Indicators Overview <https://threatconnect.readme.io/reference/common-indicators-overview>`_
- `Common Indicator Schemas <https://threatconnect.readme.io/reference/common-indicator-schemas>`_
- `Common Indicator Snippets <https://threatconnect.readme.io/reference/common-indicator-snippets>`_