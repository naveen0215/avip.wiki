# Write Data Channel    
To start a write operation, the initiator has to provide both the address information and the data ones. The address information are provided over the Write address channel, in a similar manner as a read operation.   

 Write transactions are started by request on the AW channel. Master sets AW signals like AWADDR, AWSIZE, AWLEN, AWBURST, etc. Then master raises AWVALID. At the same time master also sets data on W channel and sends each item of write data over the write data channel. The master keeps the
VALID signal low until the write data is available like WSTRB, WDATA, WLAST.     

**WRITE DATA CHANNEL SIGNALS DESCRIPTION:**   
| Signal| Source| Description| Version |
|:---------|:-----------|:---------|:---------|  
WID| Master/Manager |  The ID tag of the write data transfer | AXI3 only| 
WDATA| Master/Manager | Write data to be written in the slave[31:0]| AXI3 & AXI4|  
WSTRB| Master/Manager |Byte strobe, to indicate which bytes of the WDATA signal are valid [3:0] | AXI3 & AXI4|  
WLAST| Master/Manager | Indicates whether this is the last data transfer in a write transaction| AXI3 & AXI4|
WVALID| Master/Manager | Indicates that the write data channel signals are valid | AXI3 & AXI4|
WREADY| Slave/Subordinate |  Indicates that a transfer on the write data channel can be accepted | AXI3 & AXI4|    
  

The AXI Master asserts the WVALID signal only when it drives valid write data. The WVALID signal remains asserted until the AXI Slave accepts the write data by asserting the WREADY signal. Incase if the burst is greater than 1, when WREADY is asserted, the AXI Master must place another data on the bus,
assert WVALID and wait until WREADY is asserted. The process continues until all the bursts are completed. On last beat master asserts WLAST and performs the last beat write operation.  

After last WVALID/WREADY with WLAST asserted slave sets signals on B channel like: BID, BRESP and then raises BVALID to signal to master that response to write is done.   

**Order of writing the data:**
Masters have to put W channel data in the same order as AW channel's data. Mixing orders between multiple transactions on AW and W channels is not allowed. In AXI3 the order of write data were altered by giving its specific IDs and based on the ID specified with the write data the slave was able to identify its write address.   

At what time write data transfer can happen to the interface.

