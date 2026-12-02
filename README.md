# ome-zarr-py profile page

Welcome to the home of the ome-zarr-py organization.
This project operates as a functional subunit within the [OME open microscopy consortium](https://www.openmicroscopy.org/).
We focus on developing and maintaining the Python implementation of the OME-Zarr format,
ensuring compatibility, performance, and ease of use for the scientific imaging community.

## Relationship to OME

The ome-zarr-py project is a group of implementations registered under the [OME-owned implementations](https://github.com/ome/governance/pull/7) of the NGFF project.

## Why an OME-maintained Python stack?

It is important to have a high quality implementation under community governance for continued long-term support.
Working closely with the OMG and the OME-Zarr editors ensures the projects stay in sync with the spec development and maintenance plans.
This document discusses and communicates the design goals and development approaches of the OME-maintained Python libraries that support OME-Zarr.

### Goals of the OME-maintained Python stack
#### Goals:
- Keeps up to date with the OME-Zarr spec: implements both dev and major releases in a timely manner
- Correct implementations and descriptions of the OME-NGFF specification
- Decent performance for most use cases
- Stable API to build confidence in downstream consumers to depend on our software
- Good documentation:
  - Anybody should be able to quickly understand if the tool is useful for their use case.
  - Developers should be able to understand how to integrate the tools into their applications and workflows

#### Non-goals:
- Highest performance 
- Support all use cases
- Be the exclusive implementation

## How the OME-maintained libraries fit into the ecosystem

- Not intended to be the exclusive implementation in Python.
- Ideally, the community will build around ome-zarr-models-py as much as possible so we have a shared definition of valid OME-Zarr files.
- ome-zarr-py will be a friendly starting point for IO, but it is unlikely it will serve all use cases.
- ome-zarr-py should depend on ome-zarr-models-py and transformnd
- napari-ome-zarr should depend on ome-zarr-py

### ome-zarr-models-py

**Overall goal:** Provide a lightweight (i.e., minimal required dependencies, assumptions and IO) and performant validation library for OME-Zarr data and metadata.

### Long-term goals
- Simplify abstraction and class hierarchy


### ome-zarr-py

**Overall goal:** Low barrier: Abstract terms of the spec (fields, requirements, etc) behind stable API so that users can interact with ome-zarr data without having to be aware of the terms of the specification metadata itself

**Strict on write, flexible on read:** Provide informative feedback to users about issues with to-be-written or to-be-read ome-zarr data

**Documentation:** Be a good entrypoint into the ome-zarr-verse that guides users from simple use cases (read/write an image) to more complex scenarios (transforms, high-content-screening,etc)

**Performance:** Engineering read/write for performance is mildly out-of-scope, but we design ome-zarr-py such that other third party IO tools (i.e., tensorstore, z5, etc) can be swapped in or out easily from the front-end API


### napari-ome-zarr

**Overall goal:** A lean napari-ome-zarr reader that just works™ and provides no-code interaction with ome-zarr in napari.

#### ome-zarr-book
**Overall goal:** Provide a friendly first stop for users who would like to learn about OME-Zarr and how to use it. The book should establish clear “happy paths” for common bioimage analysis tasks using OME-Zarr.
