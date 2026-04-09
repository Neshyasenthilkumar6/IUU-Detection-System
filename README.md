1.Data Collection
Description: Gather vessel tracking and satellite data.
Working Method: Download AIS data from MarineCadastre or Global Fishing Watch and SAR imagery from Sentinel‑1.
2. Data Preprocessing
Description: Clean and standardize raw data.
Working Method: Remove duplicates, normalize timestamps, filter invalid coordinates, and extract `(ship_id, location, speed)` for AIS. For SAR, detect vessels from images.
3. EEZ Mapping
Description: Define the monitoring area.
Working Method: Use official Exclusive Economic Zone (EEZ) boundaries to filter vessel activity within national waters.
4. Baseline Behavior Modeling
Description: Understand normal maritime patterns.
Working Method:Analyze historical AIS tracks to identify common routes, fishing zones, and typical vessel speeds using clustering or statistical profiling.
5. SAR-AIS Fusion
Description: Detect “dark vessels” that turn off AIS.
Working Method:Compare SAR-detected vessels with AIS signals. Unmatched detections are flagged as potential suspicious vessels.
6. Anomaly Detection
Description:Identify unusual or illegal activity.
Working Method: Detect patterns like AIS gaps, abnormal speeds, loitering, or suspicious rendezvous points using rule-based checks or machine learning models (Isolation Forest, Autoencoders).
 7. Real-Time Alerting
Description:Monitor maritime activity continuously.
Working Method: Use stream processing (e.g., Kafka + Flink) to analyze AIS + SAR data in real-time and generate alerts for high-risk vessels.
8. Visualization & Reporting
Description:Present findings clearly to authorities.
Working Method:Map vessel tracks, anomalies, and dark vessel locations using geospatial dashboards (Kepler.gl, Deck.gl) and generate risk reports for enforcement action.
