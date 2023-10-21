[Safety](#safety)
----------

This function uses unsafe code to access a shared resource (`HOME_INTERFACE_VISITS`)without any form of synchronization. It is the caller’s responsibility to ensurethat this function is only called from a single thread at a time, or to provideappropriate synchronization mechanisms to prevent data races.