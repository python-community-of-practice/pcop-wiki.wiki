# Python Community of Practice Wiki

This wiki is meant to be a community maintained page that links to projects, utilities, proposals and other things related to using Python in a humanitarian setting.

## Humanitarian Data

[<img align="left" src="https://github.com/python-community-of-practice/pcop-wiki/raw/main/wiki_files/images/centreLogo.jpg" width="150" height="90"/>](https://centre.humdata.org/)

The [Centre for Humanitarian Data](https://centre.humdata.org/) is focused on increasing the use and impact of data in the humanitarian sector. Its vision is to create a future where all people involved in a humanitarian situation have access to the data they need, when and how they need it, to make responsible and informed decisions.<br>

[<img align="right" src="https://github.com/python-community-of-practice/pcop-wiki/raw/main/wiki_files/images/hdx_new_logo_spelled.png"   width="340" height="70"/>](https://data.humdata.org/)

The [Humanitarian Data Exchange (HDX)](https://data.humdata.org/) is an open platform for sharing data across crises and organisations. Launched in July 2014, the goal of HDX is to make humanitarian data easy to find and use for analysis.<br>

The growing collection of datasets on HDX, managed by OCHA's Centre for Humanitarian Data, has been accessed by users in over 200 countries and territories.

## Python Libraries

The Centre for Humanitarian Data has a suite of Python libraries that could be useful to humanitarian Python users and that are all publicly available on GitHub:

[HDX Python API](https://github.com/OCHA-DAP/hdx-python-api) is designed to enable you to easily develop code that interacts with the Humanitarian Data Exchange (HDX) platform. The major goal of the library is to make pushing and pulling data from HDX as simple as possible for the end user.

[HDX Python Country](https://github.com/OCHA-DAP/hdx-python-country) provides utilities to map between country and region codes and names, to convert between currencies and to match administrative level one names from different sources.

[HDX Python Utilities](https://github.com/OCHA-DAP/hdx-python-utilities) provides a range of helpful utilities for Python developers including retrieving files, handling JSON and YAML, performing operations on dictionaries and lists, emailing, date parsing

[HDX Python Database](https://github.com/OCHA-DAP/hdx-python-database) provides utilities for connecting to databases in a standard way including through an ssh tunnel if needed. It is built on top of SQLAlchemy and simplifies its setup.

[HDX Python Scraper](https://github.com/OCHA-DAP/hdx-python-scraper) is designed to enable you to easily develop code that assembles data from one or more tabular sources that can be csv, xls, xlsx or JSON. It uses a YAML file that specifies for each source what needs to be read and allows some transformations to be performed on the data. The output is written to JSON, Google sheets and/or Excel

[HDX Python GeoNode](https://github.com/OCHA-DAP/hdx-scraper-geonode) enables easy building of scrapers for extracting data from GeoNode servers