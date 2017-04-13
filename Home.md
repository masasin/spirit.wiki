# SPIRIT (Subimposed Past Image Records Implemented for Teleoperation)

This is my Masters research project.
I built a novel interface for the teleoperation of quadrotors, which allows the operator to have a third-person perspective of flight operations using only pose information and a monocular camera.

This implementation relies on a motion capture (mocap) setup to obtain the position and orientation, but it should work with any other methods, including but not limited to: RT-SLAM, LSD-SLAM, visual odometry, and distance sensors.
Changing the localization method would enable the system to be used outdoors.

## Table of Contents

* [Structure](#structure)
  * [Data retention](#data-retention)
* [Contribution](#contribution)
* [Licensing](#licensing)


## Structure
This repository utilizes a slightly modified version of Driven Data's [data science cookiecutter template](https://drivendata.github.io/cookiecutter-data-science/).
As a structure used by various projects, it should allow for easier reusability and sharing among groups.
It also helps with the reproducability of the data pipleine, and the collection of all pieces in one place.

### Data retention
Due to privacy requirements at Kyoto University, the data is not included in this repository.
If necessary, it may be acquired by contacting Prof Takahiro Endo at the Mechatronics Laboratory at endo@me.kyoto-u.ac.jp.

## Contribution
Suggested improvements and known bugs are on the [issues](https://github.com/masasin/spirit/issues/) page.
If you find something that interests you, submit your own issue, or create a pull request that I could merge.

## Licensing
* The SPIRIT software, as well as the code used for data collection and analysis, are licensed under the [MIT License](LICENSE).
* The thesis is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](reports/thesis/LICENSE.md).

Permissions beyond the scope of these licenses are administered by Jean Nassar. Please contact jeannassar5+licensing@gmail.com for more information.

Copyright © 2017 by Jean Nassar.