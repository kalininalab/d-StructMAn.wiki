The default configuration of StructMAn is the so-called _lite mode_. Alternatively, one can activate the __database mode__ with the `-d` flag. Then the pipeline locally stores processed data and results. Thus, we expect some overhead here for data the pipeline never has processed, but it will amortize when the pipeline is frequently used. In the following, we investigate some examples to better understand the differences between the lite mode and the database mode.

***
