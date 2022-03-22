The main [design goals](ethos#goals) of Pho/rm are around the use of strong "contracts".  
As with any other part of software design, this is a codified agreed data shape between two domains. In this case, the data layer and the business layer.

# Types
There are 2 main types of contract used by Pho/rm:
1. Get/retrieve contracts, for [retrieving entities](howto-get) from the datasource
1. Action contracts, for [sending data](howto-call) or performing actions on the datasource

The referenced pages go in to detailed examples of how to use each type of contract.

# Naming
Pho/rm will automatically attempt to resolve the default schema (namespace) for a datasource on connection.  
This value can be set specifically on each contract using a `DataMemberAttribute` or `PhormContractAttribute`.

Each database object type can have prefixes set, to automatically name contract and entity usage correctly.