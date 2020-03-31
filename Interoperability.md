## Range to Laser Scan

This node is responsible for converting `Range` messages to `LaserScan` messages for SLAM packages (or other packages) which don't accept `Range` as input.

### Parameters

* `~publish_combined_topic`, `bool`: whether to publish a single combined topic for all ranges, useful as most SLAM packages only accept a single scan topic (default: `true`).
* `~publish_separate_topics`, `bool`: whether to publish separate topics for every converted range (default: `false`).
* `~fov_adjustment`, `float`: adjustment to the laser scan points to make them cover a larger or smaller area than the field of view of the range source would have, 0.5 means half the effective field of view, 2.0 means double, so on (default: 1.0).
* `~robot_root`, `namespace`: the root namespace of the robot to convert range topics for (default: current namespace).

### Published Topics

* `interop/range_to_laser/combined`, `LaserScan`: the combined `Range`s as `LaserScan`s.
* `interop/range_to_laser/{TOPIC_PATH_FROM_ROBOT_ROOT}`, `LaserScan`: the individual `Range`s as `LaserScan`s.

### Subscribed Topics

* All `Range`s under the `robot_root`.
