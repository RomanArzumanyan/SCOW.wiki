## scow_Steel_Thread

The basic structure in SCOW. It represents Platform, Device, Context & 3 command queues together:
* Host to Device queue
* Device to Host queue
* Queue for OpenCL kernel execution

scow_Steel_Thread is created with `Make_Steel_Thread()` function around selected OpenCL Device:
`scow_Steel_Thread *thread = Make_Steel_Thread(Pick_Device_By_Type(CL_DEVICE_TYPE_GPU));`