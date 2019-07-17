## PCI helpers

LAI provides a few helpers for PCI access
```cpp
/* PCI helpers are located in <lai/helpers/pci.h> */

/* Routes the PCI IRQ for the device at seg:bus:slot:function, and returns it in dest
 * Returns 0 on success and 1 on failure
 * This function is deprecated in favour of lai_pci_route_pin, since this function does not take the pin number and that is required to route IRQs for devices behind bridges */
int lai_pci_route(acpi_resource_t *dest, uint16_t seg, uint8_t bus, uint8_t slot, uint8_t function);

/* Routes the PCI interrupt pin for the device at seg:bus:slot:function, and returns it in dest
 * Only routes interrupts from the root bus
 * Returns a lai_api_error_t */
lai_api_error_t lai_pci_route_pin(acpi_resource_t *dest, uint16_t seg, uint8_t bus, uint8_t slot, uint8_t function, uint8_t pin);

/* Finds a device under the bus node, with slot:function, it returns the node or NULL
 * Note: Not every PCI device has an AML node, the fact that this function returns NULL doesn't mean that the device doesn't exist */
lai_nsnode_t *lai_pci_find_device(lai_nsnode_t *bus, uint8_t slot, uint8_t function, lai_state_t *state);

/* Finds the AML node for the bridge at seg:bus and returns it or NULL if it can't find it
 * Note: Although the ACPI Specification (6.3) doesn't state that the _BBN (Base bus number) is allowed to not exist, on a lot of systems (Including QEMU) it doesn't so this function assumes 0 for a non-existant _BBN like it does for _SEG (PCIe Segment Group) */
lai_nsnode_t *lai_pci_find_bus(uint16_t seg, uint8_t bus, lai_state_t *state);
```