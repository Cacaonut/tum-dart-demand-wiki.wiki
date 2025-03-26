## Concept
#### Can this model be used to predict the demand at a certain bus stop?
Not really. This model is designed to determine the most likely land use zone for a given bus stop, not the other way around. While its methodology may suggest that it estimates the demand each zone projects onto adjacent bus stops, this is only for the purpose of determining the proportional zonal impact at each stop. Predicting the actual volume of trips at a stop would require additional key factors not included in this model by design. Most notably, it would necessitate accounting for which bus services are available at each stop and matching this information with travelers’ optimal routes.

## Application
#### How can I simulate only feeder trips?
Since merging of consecutive trips is necessary for building an accurate model, a simple geographic filter is not sufficient here. Thus, after generating a model using merged trips, rerun the `prepare_data.py` script using `--merge False`. This will output cleaned and geocoded trips which are not yet merged. You can implement your own script (preferably in the `scripts/custom` folder) to filter and/or merge based on any specific properties. For inspiration, look at `src/preprocessing/merging.py` and `src/inference/trip_filtering.py`.

#### How to debug scripts?
Simply comment `@logger.catch` just before the script's main method. This will cause the script to throw any exceptions that the debugger can then process.

#### How to use updated land use plans?
Download or convert your desired land use plan from URA as a GeoJSON file. You can preprocess the land use data using the provided [notebook](https://github.com/Cacaonut/tum-dart-demand-wiki/blob/main/notebooks/landuse_data_preprocessing.ipynb). Finally, project the data to [SVY21](https://app.sla.gov.sg/sirent/About/PlaneCoordinateSystem), e.g., using QGIS.

#### How to use updated HDB or private residence data?
Both datasets can be downloaded from HDB and URA, respectively. They should be converted to GeoJSON, projected to SVY21, and transformed from a polygon layer to centroids. You can use QGIS for this step: [Centroids](https://docs.qgis.org/3.40/en/docs/user_manual/processing_algs/qgis/vectorgeometry.html#qgiscentroids).