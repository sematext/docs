title: Geo Map
description: Color countries on a map by the value of a metric or the number of log events, and choose the tag that holds the country.

A Geo Map colors each country by its value. Use it to see, for example, which countries most of your requests come from.

The values cover the time range selected at the top right of the report. Point to a country to see its value.

Geo Map needs a Standard plan or higher for every App it gets data from.

## Before You Start

Your data needs a tag or field with the country in it. If your logs contain IP addresses, send the address in a field of the [Geo type](/docs/logs/field-types/#geo). Sematext Logs then adds the country code, for example in `geo.country_iso_code`.

## Choose the Data

To add a map, follow the [Quick Start](/docs/dashboards/quick-start/). To change one, open its **...** menu and choose **Edit component**.

1. Select the **App** and the metric to show. For logs, select **count** to show the number of log events.
2. In the **Geo** section, select the **Geo Tag**, which is the tag that holds the country. If it is not in the list, type its name.
3. In **Tag Type**, select the format of the country values.

![Geo Map settings with the Geo section outlined: Geo Tag is geo.country_iso_code and Tag Type is 2 Letter ISO Code](/docs/images/dashboards/geomap-geo-tag.webp)

The tag type can be a country name, a 2 or 3 letter ISO code, or a 2 or 3 letter World Bank code. The default is the 2 letter ISO code, such as `US` or `DE`. If the type doesn't match your data, the map has no colored countries.

You don't need to add the country to [Group by](/docs/dashboards/chart-builder/#group-by), because the map already groups the data by it. If you group by another tag, the map shows one group at a time. Choose which one in the map's **...** menu.

## Change the Colors

In **Style**, choose the **Color Scheme**. **Max Ranges** sets how many color steps the map uses. The default is 5.
