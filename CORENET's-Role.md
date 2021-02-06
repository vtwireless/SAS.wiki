# CORENET
CORENET is a server which enables use of USRPs that are located in Kelly Hall. Since CORENET has real radios that can register in the SAS, code has been written to interface the nodes with the SAS. The main Python script is `socket_to_sas.py`.

## Architecture

[image source - Page 5](https://winnf.memberclicks.net/assets/CBRS/WINNF-TS-0016.pdf)

## Design
Beginning with GNU Radio Companion, a Python script was generated to create a TX USRP. From there, code was written to modify/wrap that generated script in order to create an interface to the SAS.

### GNU Radio Flowgraphs
#### TX
For the case of the TX USRP, a [Signal Source](https://wiki.gnuradio.org/index.php/Signal_Source) block was connect to a [UHD:USRP Sink](https://wiki.gnuradio.org/index.php/USRP_Sink). The wrapping code allows a user to pass in data to essential recreate this flowgraph and execute it.
#### RX
For the case of RX, a [UHD:USRP Source](https://wiki.gnuradio.org/index.php/USRP_Source) is connected to a Probe. The probe delivers the data received from the USRP in the Python script, which can be sent to the SAS for spectrum sensing purposes.