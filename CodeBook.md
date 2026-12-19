# Code Book

## Data Source
The raw data comes from the UCI Machine Learning Repository: Human Activity Recognition Using Smartphones Data Set, collected from Samsung Galaxy S II smartphone accelerometers and gyroscopes across 30 subjects performing 6 activities.

## Transformations Performed
1. **Merged Datasets**: Combined `X_train.txt` and `X_test.txt`, `y_train.txt` and `y_test.txt`, and `subject_train.txt` and `subject_test.txt` into one unified dataset.
2. **Extracted Measurements**: Selected columns containing `mean` or `std` (standard deviation), resulting in 86 measurement columns plus `subject` and `activity`.
3. **Descriptive Activity Names**: Replaced numeric activity codes (`1`–`6`) using `activity_labels.txt`.
4. **Descriptive Variable Names**: Expanded abbreviations (`Acc` to `Accelerometer`, `Gyro` to `Gyroscope`, `Mag` to `Magnitude`, leading `t` to `Time`, leading `f` to `Frequency`, `BodyBody` to `Body`).
5. **Independent Tidy Dataset**: Grouped the dataset by `subject` and `activity` and calculated the mean of each measurement variable, producing `TidyData.txt` (180 rows × 88 columns).

## Identifiers
* `subject`: Integer ID of the test participant (`1` to `30`).
* `activity`: Activity performed (`WALKING`, `WALKING_UPSTAIRS`, `WALKING_DOWNSTAIRS`, `SITTING`, `STANDING`, `LAYING`).

## Measurement Variables (Columns 3–88)
All remaining 86 columns represent the average (mean) of normalized accelerometer and gyroscope signals (bounded within `[-1, 1]`, unitless) grouped by `subject` and `activity`, including time-domain body/gravity acceleration, jerk, gyroscope, magnitude, and frequency-domain FFT signals.
