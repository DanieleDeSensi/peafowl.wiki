This guide outlines the main criteria for porting an OpenDPI/nDPI dissector to Peafowl.

## nDPI Dissectors

In [nDPI](https://github.com/ntop/nDPI), protocol dissectors are located in `src/lib/protocols/` 

A standard nDPI dissector is primarily composed of two functions:

#### Main Function
`init_{proto-name}_dissector`

The Main function initializes a dissector and accepts three args:

* `struct ndpi_detection_module_struct ​ * ​ ndpi_struct`
  * Pointer to the main struct to keep info about protocol (details in ​`src/include/ndpi_typedefs.h`)
*  `u_int32_t ​id`
   * 4 bytes int representing the unique ID for that protocol
*  `NDPI_PROTOCOL_BITMASK ​*​ detection_bitmask`
   * Pointer to bitmask (internal stuff for nDPI)

#### Dissector Function
​`ndpi_search_{proto-name}`

The Dissector function is in charge of the actual protocol dissection and accepts two args:

* `struct ndpi_detection_module_struct * ​ndpi_struct`
* `struct ndpi_flow_struct ​* ​flow`
   * pointer to `flow` struct containing packet details (pointer to payload, l4 proto, ports, direction, payload
length, etc)

*NOTE: Flow is a 5-tuple in common between nDPI and Peafowl (details in `src/include/ndpi_typedefs.h`)*

When dissection is done, nDPI calls the function ​`ndpi_set_detected_protocol` ​to set the packet and consequently the flow associated with it to the returned protocol.

-----

# Peafowl Dissectors

Once we understand how a protocol dissector is formed in nDPI, we can recreate it in Peafowl by simply respecting the different structs holding protocol informations.

### 1. Define Dissector Protocol and Identifier

Each new protocol in peafowl should allocate the next available numeric identifier (see `inspectors/protocols_identifiers.h`​)

#### Example

```c
enum protocols{
DPI_PROTOCOL_DNS = 0,
DPI_PROTOCOL_DHCP,
...
DPI_PROTOCOL_NEW
}
```

### 2. Define Dissector String Representation (name)

In file ​`src/api.c` ​add a string representation for the protocol, by adding the string with ​new protocol name to the _protocols_strings_ array. The position of the string in the array must be equal to the corresponding enum value. 

#### Example:
```c
static const char * protocols_strings[]​ = {
"DNS",
"DHCP",
...,
"NEW_NAME"
}
```

### 3. Create the Dissector

To create a new Peafowl dissector, implement a `C` function with the following signature and semantic:
```c
u_int8_t check_newproto ​(dpi_library_state_t* state,    // The state of the library
                         dpi_pkt_infos_t* pkt,          // The parsed info about the current packet
                         const unsigned char* app_data, // Pointer to the beginning of the L7 data
                         u_int32_t data_length,         // The length of the L7 data
                         dpi_tracking_informations_t* t // State of the connection (see later)
);
```

### 4. Declaration

The function declaration must be put in ​ `inspectors/inspectors.h`

### 5. Definition

The function definition must be put in a new source file in inspectors folder (e.g. `inspectors/new_protocol.c`​) and then added to the ​`inspectors/Makefile`​ targets:
```
TARGET = dns.o dhcp.o ... new_protocol.o
```

### 6. Dissector Flow
If the inspector needs to store information about the application flow, add an appropriate structure in the flow data description (in ​`src/api.h` ​find `struct dpi_tracking_informations`).

```c
typedef struct dpi_tracking_informations {
[...]
/* Protocol dissector support data */
[...]
/** ​ New protocol ​Tracking informations. **/
void* newproto_state;
} ​ _dpi_tracking_informations_t;_
```

### 7. Add the dissector to the set of inspectors. 

This can be done by inserting a pointer to the corresponding function into an appropriate array (​ `src/api.c`​):

```c
static const ​dpi_inspector_callback ​const inspectors ​[DPI_NUM_PROTOCOLS] =
{
  [DPI_PROTOCOL_DHCP] = check_dhcp,
  [DPI_PROTOCOL_DNS] = check_dns,
  ...,
  [DPI_PROTOCOL_NEW] = check_newproto
}
```

### 8. Allocate Ports
If the protocol usually run on one or more predefined ports, specify the association between the ​ ports ​and the ​ protocol identifier ​(​ `src/api.c` ​):

```c
static const​ dpi_l7_prot_id ​const
dpi_well_known_ports_association_tcp ​[DPI_MAX_UINT_16+1] =
{
  [0 ... DPI_MAX_UINT_16] = DPI_PROTOCOL_UNKNOWN,
  [port_dns] = DPI_PROTOCOL_DNS,
  [port_http] = DPI_PROTOCOL_HTTP,
  ...,
  **[port_newproto] = DPI_PROTOCOL_NEW**
}
```
_NOTE: The same thing must be done for protocol run over UDP (​`dpi_well_known_ports_association_udp`)_

-----------

## TEST for New Dissectors

1. Place a ​`.pcap`​ file containing some packets for the protocol in the ​`./test/pcaps` directory.

*NOTE: If the protocol is a TCP-based protocol, check that the .pcap contains the SYN packets
which open the TCP connection*

2. Add a test file ​`testNewProto.cpp` ​under ​directory `test/`:

```c
#include "common.h"
TEST(NewProtoTest, Generic) {
std::vector<uint> protocols;
getProtocols("./pcaps/new_proto.pcap", protocols);

EXPECT_EQ(protocols[DPI_PROTOCOL_NEW], (uint) ​ N ​); // N is the num ID for proto
}
``` 

