# Write Data Channel    
To start a write operation, the initiator has to provide both the address information and the data ones. The address information are provided over the Write address channel, in a similar manner as a read operation.   

 Write transactions are started by request on the AW channel. Master sets AW signals like AWADDR, AWSIZE, AWLEN, AWBURST, etc. Then master raises AWVALID. At the same time master also sets data on W channel and sends each item of write data over the write data channel. The master keeps the
VALID signal low until the write data is available like WSTRB, WDATA, WLAST.     

**WRITE DATA CHANNEL SIGNALS DESCRIPTION:**   










Master is not allowed to wait for AW channel request to be accepted before asserting WVALID.  


