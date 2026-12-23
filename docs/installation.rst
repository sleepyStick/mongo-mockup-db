============
Installation
============

Install MockupDB with pip:

    $ python -m pip install mockupdb

To read compressed requests, MockupDB needs the library for the compressor the
client uses:

* zlib: no extra package.
* snappy: install ``python-snappy``.
* zstd: install ``backports.zstd`` on Python 3.13 and older. Newer versions
  include zstd support.
