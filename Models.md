### Core Models
Evoca is built to be as flexible as possible:


* **Channel** ( Biggest information unit, it describes a container of **Incidents** )
  * **Record** {abstract} ( Smallest info. unit, it describes a single incident sent by an user )
    * **OjoVozRecord** ( A child of **Record** with specialized variables and methods)
* **TimeBot** {abstract} ( A helper class to manage time events )
* **ChannelType** ( A configuration file for **channels**, it contains a set of **Dimensions**)
  * **Dimension** ( To define yet )


