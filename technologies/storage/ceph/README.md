# Ceph

## Introduction

The Computer Systems Lab uses [Ceph](https://ceph.com) as its main storage infrastructure. We chose to use Ceph because of its scalability, redundancy, and reliability. 

Ceph is developed by Red Hat, Inc. and is used by organizations like CERN, Cisco, T-Mobile, and various educational institutions around the world.

## Servers

Currently, we have 3 monitor/manager/metadata servers and a total of 33 OSDs — 30 OSDs with 10TB disks and 3 OSDs with 4TB disks. (combined capacity of 312TB!) Here are our servers: [karel](../../../machines/ceph/karel.md), [wumpus](../../../machines/ceph/wumpus.md), and [stobar](../../../machines/ceph/stobar.md)

## Architecture

A Ceph promo video is available [here](https://www.youtube.com/watch?v=0bdIcqgAbKQ).

[This video](https://www.youtube.com/watch?v=PmLPbrf-x9g) provides a good technical overview of Ceph from the Ceph Project Lead.

Ceph is composed of four different daemons: monitors, managers, object storage daemons, and metadata server daemons.  The backend storage layer is called the Reliable Autonomous Distributed Object Store \(RADOS\).

 Ceph was developed from the ground up to protect against hardware failures and corruption by distributing data across multiple hard drives hosted on multiple servers. The data written to each hard drive is managed by an object storage daemon \(OSD\) and the state of the cluster is managed by a set of monitors \(mon\). Using a state-of-the art algorithm, data is stored in various placement groups \(PGs\) which are replicated across multiple OSDs and served out to appropriate clients by the monitors.

The data itself is distributed according to the Controlled, Replicated Under Scalable Hashing \(CRUSH\) algorithm.  At least a majority of the monitors must agree to the state of the cluster and resolves differences in the main cluster map.  The monitors also store the CRUSH map.

Manager daemons provide an interface for outside systems to access data about the cluster.

Metadata server daemons are responsible for managing metadata for the CephFS file system.

