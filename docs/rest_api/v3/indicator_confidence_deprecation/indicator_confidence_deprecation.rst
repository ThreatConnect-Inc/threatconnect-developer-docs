================================
Indicator Confidence Deprecation
================================

Indicator confidence deprecation is an automated process that lowers an Indicator's confidence rating over time if the Indicator is not being maintained through updates. When you configure a confidence deprecation rule for a given Indicator type, ThreatConnect will lower the Indicator's confidence rating by a certain amount or percentage if the Indicator is not updated during the specified time interval. Certain updates restart the interval even if the confidence rating does not change. If the Indicator's confidence rating drops to 0, ThreatConnect will either do nothing, set the Indicator status to inactive, or delete the Indicator, depending on how you have configured the rule. For more information, see `Indicator Confidence Deprecation <https://knowledge.threatconnect.com/docs/indicator-confidence-deprecation>`_ in the ThreatConnect knowledge base.

.. note::
    When you use the v3 API to update an Indicator that has an active confidence deprecation rule and a confidence rating above 0, the update restarts the deprecation interval. This is true even if the request body does not include ``confidence``. It is also true if the update only changes the Indicator's tags, attributes, security labels, associations, or private flag.

    The interval does not restart if the confidence deprecation rule is configured to lock the deprecation schedule. Updating an Indicator's confidence rating to 0 ends the deprecation schedule.

ThreatConnect Query Language (TQL) deprecation requests are one-time requests that allow you to deprecate a set of Indicators defined by a TQL query within a single owner and for a single Indicator type. Each request runs asynchronously after it is validated and saved. You can use TQL deprecation requests to bulk deprecate Indicators imported into an owner by a playbook, feed, or app. For example, you can use a TQL deprecation request to lower the confidence ratings assigned to Indicators by a third-party source.

The ThreatConnect v3 API allows you to preview, execute, and retrieve the status of TQL deprecation requests.

For more information on the ``/v3/indicators/deprecate`` API endpoint, see the following documentation in the ThreatConnect Developer Hub:

- `Indicator Confidence Deprecation Overview <https://threatconnect.readme.io/reference/indicator-confidence-deprecation-overview>`_
- `Indicator Confidence Deprecation Schemas <https://threatconnect.readme.io/reference/indicator-confidence-deprecation-schemas>`_