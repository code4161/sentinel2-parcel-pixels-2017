# Sentinel-2 parcel pixels, 2017

Pixel samples of farm parcels in Denmark and western France from Sentinel-2 Level-1C images of 2017. Each file is a NumPy array of unsigned 16-bit integers with four axes: parcel, date, band and pixel. Values are top-of-atmosphere reflectance times 10,000. The bands are B02, B03, B04, B08, B05, B06, B07, B8A, B11 and B12. Each parcel has 16 pixels.

The files hold no crop labels, no parcel identifiers and no positions. Rows are in random order.

## Source and licence

Derived from the TimeMatch Dataset by Joachim Nyborg, Charlotte Pelletier, Sébastien Lefèvre and Ira Assent, doi 10.5281/zenodo.6542639, licence CC BY 4.0. Changes: two of the four tiles were kept, 16 pixels were drawn at random from each parcel, and the rows were put in a new order. Contains modified Copernicus Sentinel data 2017.

These files are shared under the same licence, CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
