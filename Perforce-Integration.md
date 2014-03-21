The Shotgun Toolkit Perforce integration streamlines the process of working with Perforce from within the various Toolkit apps and engines.

Perforce operations are built into the standard Toolkit File Manager & Publish apps so they just happen as part of the normal workflow.  Perforce changes and file revisions are then tracked in Shotgun against the correct assets and tasks.

This frees up your artists to concentrate more on creating amazing assets and less on the process of managing those assets within Perforce.

# Who is this for?

The initial release of the Perforce integration is targeted at a typical Games workflow where Artists will usually work with the latest version of assets and files.  

It doesn't provide a VFX workflow where artists will often need to work with older versions of an asset.  However, this is something we would be very interested in discussing with anybody that wants to work with Perforce in this way so please contact toolkitsupport@shotgunsoftware.com if this is something you would be interested in.

# Implementation

The integration consists of a number of parts including a new framework, a couple of new apps and a set of custom hooks that work with our regular apps:

[image]

## 1. Perforce Framework

LINKBOX_APP:shotgunsoftware/tk-framework-perforce

## 2. Multi Perforce App

LINKBOX_APP:shotgunsoftware/tk-multi-perforce

## 3. Custom hooks

## 4. Perforce <-> Shotgun Sync Daemon

LINKBOX_APP:shotgunsoftware/tk-shell-perforcesync

# Restrictions

There are currently some restrictions when using Toolkit with Perforce - these are actively being addressed and will be lifted in a future release.

1. Perforce Workspace Mapping
2. Configuration location

# Example Configuration

We provide an example Games configuration that incorporates...

LINKBOX_APP:shotgunsoftware/tk-config-games

# Feedback

We're always very interested in discussion and feedback...

