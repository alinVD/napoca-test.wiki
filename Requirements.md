# Introduction

# Information to manage

## Host Resources

Host resources describe hardware specifications for hosts. They are used as a template to specify the hardware of actual execution nodes.
 
```typescript
interface HostResources{
  id: String, // the ID of this Host Resource
  vcpus: Number, // number of virtual cores the host has. might be larger than actual cores
  memory: Number, // the amount of memory available to VMs in bytes
  devices: [type: String]: Number, // the number of devices of each type
}
```

## Hosts

The hosts are the actual pieces of hardware.

```typescript
interface Host{
  id: String, // The internal ID of the host
  name: String, // Name of the host
  capabilities: String, // The HostResource ID describing the capabilities
}
```

## Bricks

The bricks are used to specify hardware requirements for VMs. The data structure is identical to `HostResources`

```typescript
interface Brick{
  id: String, // the ID of this Host Resource
  vcpus: Number, // number of virtual cores the host has. might be larger than actual cores
  memory: Number, // the amount of memory available to VMs in bytes
  devices: [type: String]: Number, // the number of devices of each type
}
```

## Batch Job

A batch job specifies a task to be executed