A description of all configuration parameters can be found here : [Config Parameters](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Configuration-File-parameters). 

| Robot   | Description | 
| ----------- | ----------- | 
| RX_SAR robot | The robot which running the toolbox and calculating relative angle-of-arrival to the other robot |
| TX_Neighbor robot | The robots neighboring to RX_SAR. Can also be a standalone node instead of an actual robot |

### Updating the config file 
The config file 'config_3D_SAR.json' is located in the config directory. The below snippets are for the sample data provided with this code repository, in the data/Sample_data folder.

1. [Add the MAC_ID](https://github.com/Harvard-REACT/WSR-WifiDriver#modified-driver-and-firmware-setup-steps) and the location of the csi.dat file, obtained when collecting channel data - [example here](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Collecting-first-sample), in the config file for the robot. 

For the RX_SAR_Robot robot use the 'mac_id' filed in input_RX_channel_csi_fn. e.g
```
"input_RX_channel_csi_fn":{
    "input_RX_channel_csi_fn":{
        "desc":"Reverse channel csi File stored on the RX robot which is performing 3D SAR",
        "value":{           
            "mac_id":"00:21:6A:53:89:D2",
            "csi_fn":"/WSR_Project/WSR-Toolbox-cpp/data/Sample_data/csi_rx_2021-06-27_202550.dat"
        }
    }
```

For TX_Neighbor robot use the 'mac_id' field in input_TX_channel_csi_fn to update details.:
```
  "input_TX_channel_csi_fn":{
      "desc":"Reverse channel csi File stored on the RX robot which is performing 3D SAR",
        "value":{
            "tx2":{
                "mac_id":"00:21:6A:3F:17:5A",
                "csi_fn":"/WSR_Project/WSR-Toolbox-cpp/data/Sample_data/csi_tx2_2021-06-27_202550.dat"
            },
            "tx3":{
                "mac_id":"00:21:6A:30:D2:3C",
                "csi_fn":"/WSR_Project/WSR-Toolbox-cpp/data/Sample_data/csi_tx3_2021-06-27_202550.dat"
            },
            "tx4":{
                "mac_id":"00:21:6A:B2:6E:FA",
                "csi_fn":"/WSR_Project/WSR-Toolbox-cpp/data/Sample_data/csi_tx4_2021-06-27_202550.dat"
            }
        }
  }
```
Note: Multiple TX_Neighbor robots can be added with id as tx1 (,tx2,tx3...and so on). Only add relative path of the repository.


2. Add the location of the file containing displacement information of the RX_SAR robot in the field input_trajectory_csv_fn_rx.
```
    "input_trajectory_csv_fn_rx":{
        "desc":"Trajectory fiile",
        "value":"/WSR_Project/WSR-Toolbox-cpp/data/Sample_data/rx_trajectory_2021-06-27_202550_.csv"
    },
```

3. The groundtruth positions of the TX_Neighbor robot can be added (if known) in the field (for the corresponding tx):
```
    "true_tx_positions":
    {
        "desc":"True groundtruth positions of TX for checking accuracy",
        "value":
        {
          "tx0":{
            "position":{ 
            "x": 0,
            "y": 0,
            "z": 0
            },
            "orientation": {
              "x": 0,
              "y": 0,
              "z": 0,
              "w": 0
            }
          },
          "tx1":{
              "position":{ 
              "x": -2.48014688492,
              "y": -0.0483481697738,
              "z": 0.97895771265
              },
              "orientation": {
                "x": 0.0168978497386,
                "y":-0.006858184468,
                "z": 0.453646808863,
                "w": -0.890995025635
              }
            },
            "tx2":{
              "position":{ 
              "x": -2.42,
              "y": 2.65,
              "z": 0.72
              },
              "orientation": {
                "x": 0,
                "y": 0,
                "z": 0,
                "w": 0
              }
            },
            "tx3":{
              "position":{ 
              "x": 2.53,
              "y": -2.65,
              "z": 0.85
              },
              "orientation": {
                "x": 0,
                "y": 0,
                "z": 0,
                "w": 0
              }
            },
            "tx4":{
              "position":{ 
              "x": -3.73,
              "y": -1.49,
              "z": 0.35
              },
              "orientation": {
                "x": 0,
                "y": 0,
                "z": 0,
                "w": 0
              }
            }
        }
    }
```