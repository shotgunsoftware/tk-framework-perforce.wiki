We're currently working on the docs for this framework but in the mean time, for a more high-level overview of how we've integrated Perforce into Shotgun Pipeline Toolkit, please see this page:

LINKBOX_DOC:54:Overview of Perforce integration in Toolkit

# What's included in the Framework?

Rather than just wrap the Perforce API, the Perforce framework provides...

# P4Python

The Toolkit Perforce integration uses the standard P4Python modules provided by Perforce.  This framework includes versions of P4Python that are compatible for various operating systems & applications but just in case the version you need isn't included then it will just load it from your Python path if it can.