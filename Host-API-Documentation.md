# Host API Documentation
The following page describes what functions the host OS must implement in order to use LAI.

## laihost functions

These are functions that need to be implemented by the host OS, however all these functions are made weak so if they are not implemented and needed lai will gracefully call laihost_panic()

These functions are in `<lai/host.h>`
### Logging

```c
/* Logs a message. level can either be LAI_DEBUG_LOG for debugging info,
   or LAI_WARN_LOG for warnings */
void laihost_log(int level, const char *msg);

/* Reports a fatal error, and halts. */
__attribute__((noreturn)) void laihost_panic(const char *msg);
```

### Memory management

```c
/* Self-explanatory */
void *laihost_malloc(size_t);
void *laihost_realloc(void *, size_t);
void laihost_free(void *);

/* Maps count bytes from the given physical address and returns
   a virtual address that can be used to access the memory. */
void *laihost_map(size_t address, size_t count);

/* Unmaps count bytes from the given virtual address.
   LAI only calls this on memory that was previously mapped by laihost_map(). */
void laihost_unmap(void *pointer, size_t count);
```

### Table access

```c
/* Returns the (virtual) address of the n-th table that has the given signature,
   or NULL when no such table was found. */
void *laihost_scan(char *sig, size_t index);
```

### Port access

```c
/* Write a byte/word/dword to the given I/O port. */
void laihost_outb(uint16_t port, uint8_t val);
void laihost_outw(uint16_t port, uint16_t val);
void laihost_outd(uint16_t port, uint32_t val);

/* Read a byte/word/dword from the given I/O port. */
uint8_t laihost_inb(uint16_t port);
uint16_t laihost_inw(uint16_t port);
uint32_t laihost_ind(uint16_t port);
```

### PCI configuration space access

```c
/* Write a byte/word/dword to the given device's PCI configuration space
   at the given offset. */
void laihost_pci_writeb(uint16_t seg, uint8_t bus, uint8_t slot, uint8_t fun, uint16_t offset, uint8_t val);
void laihost_pci_writew(uint16_t seg, uint8_t bus, uint8_t slot, uint8_t fun, uint16_t offset, uint16_t val);
void laihost_pci_writed(uint16_t seg, uint8_t bus, uint8_t slot, uint8_t fun, uint16_t offset, uint32_t val);

/* Read a byte/word/dword from the given device's PCI configuration space
   at the given offset. */
uint8_t laihost_pci_readb(uint16_t seg, uint8_t bus, uint8_t slot, uint8_t fun, uint16_t offset);
uint16_t laihost_pci_readw(uint16_t seg, uint8_t bus, uint8_t slot, uint8_t fun, uint16_t offset);
uint32_t laihost_pci_readd(uint16_t seg, uint8_t bus, uint8_t slot, uint8_t fun, uint16_t offset);
```

### Sleep

```c
/* Sleeps for the given amount of milliseconds. */
void laihost_sleep(uint64_t ms);
```

### Other

```c
/* Reports information about a variable.
   This function does not need to be implemented. */
void laihost_handle_amldebug(lai_variable_t *var);
```

## Configuration functions

Lai also has a few functions that need to be called by the host OS in order to give information about the system,
these functions are in `<lai/core.h>`
```cpp
/* This function sets the ACPI revision of the system since this is not clear to lai since it does not have access to the RSDP */
void lai_set_acpi_revision(int revision);

```