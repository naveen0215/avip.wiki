# Write Data Channel    
To start a write operation, the initiator has to provide both the address information and the data ones. The address information are provided over the Write address channel, in a similar manner as a read operation.   

 Write transactions are started by request on the AW channel. Master sets AW signals like AWADDR, AWSIZE, AWLEN, AWBURST, etc. Then master raises AWVALID. At the same time master also sets data on W channel and sends each item of write data over the write data channel. The master keeps the
VALID signal low until the write data is available like WSTRB, WDATA, WLAST.     

**WRITE DATA CHANNEL SIGNALS DESCRIPTION:**   
| Signal| Source| Description| Version |
|:---------|:-----------|:---------|:---------|  
WID| Master/Manager |  Write ID tag. This signal is the ID tag of the write data transfer. The WID value must match the AWID value of the write transaction | AXI3 only| 
WDATA| Master/Manager | Write data to be written in the slave. The write data bus can be 8, 16, 32, 64, 128, 256, 512, or 1024 bits wide.| AXI3 & AXI4|  
WSTRB| Master/Manager |Write strobes. This signal indicates which byte lanes to update in memory. There is one write strobe for each eight bits of the write data bus. Therefore, WSTRB[n] corresponds to WDATA[(8 × n) + 7:(8 × n)] | AXI3 & AXI4|  
WLAST| Master/Manager | Indicates whether this is the last data transfer in a write transaction| AXI3 & AXI4|
WVALID| Master/Manager |Write valid. This signal indicates that valid write data and strobes are available: 1 = write data and strobes available 0 = write data and strobes not available | AXI3 & AXI4|
WREADY| Slave/Subordinate |  Write ready. This signal indicates that the slave can accept the write data: 1 = slave ready 0 = slave not ready | AXI3 & AXI4|    
  

The AXI Master asserts the WVALID signal only when it drives valid write data. The WVALID signal remains asserted until the AXI Slave accepts the write data by asserting the WREADY signal.   
 Incase if the burst is greater than 1, when WREADY is asserted, the AXI Master must place another data on the bus,
assert WVALID and wait until WREADY is asserted. The process continues until all the bursts are completed. On last beat master asserts WLAST and performs the last beat write operation.  
 Based on the WSTRB[3:0] value the WDATA is transferred in each cycle. WSTRB has to be given value as 4'b1111 for tranferring 32 bit of data. Each bit represents the each byte of WDATA.
 
  

After last WVALID/WREADY with WLAST asserted slave sets signals on B channel like: BID, BRESP and then raises BVALID to signal to master that response to write is done. 

**Order of writing the data:**    

Masters have to put W channel data in the same order as AW channel's data. Mixing orders between multiple transactions on AW and W channels is not allowed. In AXI3 the order of write data were altered by giving its specific IDs and based on the ID specified with the write data the slave was able to identify its write address.  

**Cause for Deadlock Condition during write operation:**  
If the master is allowed to wait for AW  to be accepted even after putting W channel data. This attempt of transferring data into slave is not possible as master has not given any address for writing the data. This condition may create a deadlock.   
  
To prevent a deadlock situation, we must observe the dependencies that exist between the handshake signals.
In any transaction: the VALID signal of one AXI component must not be dependent on the READY signal of the other component in the transaction the READY signal can wait for assertion of the VALID signal. 

**For example:**   
If the WDATA ,WVALID and WREADY is asserted before asserting the AW channel, then there will be dependency on AW channel for the address of the slave and meanwhile slave is also ready to receive the data but it is still waiting for AW channel to get asserted this creates a deadlock condition(slave does'nt perform any operation untill this active write transaction is completed).   

**Why AXI4 does'nt support WID:**    

AXI4 has removed the support for write data interleaving hence data has to strictly follow the AW order. If there is WID signal then it may violate the write data by merging with different WID values.  

  





