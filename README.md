## Flow Screenshot

[Flow in Node-RED](docs/image.png)

## Integration Patterns Used

**Content based router:** Switch node which checks for _msg.source_ property and used to route flow to correct translator function according to _orderType_ received from parameters of the request. Before this node, at first, there is function node execute, which is crucial for the next steps to correctly fulfill and identify msg.source.

**Message translator:** I have used message translator pattern; in Node-RED there is three functions used straight after the content-based router. Their task is to convert each source-specific format into canonical model (based on provided schema). They handle timestamps: conversion from epoch to ISO (human readable format). Also mapping of all fields is conducted respectively, all fields which are not in request marked as _null_ value in final version of translating the message.

**Splitter and Join (aggregator)**: First one break previously prepared items in separate function into individual messages, each of these messages (items) are enriched independently from others, but in parallel. After enriching they are again assembled back altogether as an array of enriched items.

**Message Enricher:** each item independently is enriched with fields like _unitPrice, currency,_ and _taxRate_ fetched from GET _/pricing/:productid_ endpoint.

## Canonical Data Model

The canonical schema was already provided at the start of the task in the existing files (canonical-schema.json). My task was to understand the structure and around what fields it was designed to implement correct translation functions. Making all incoming the same structured as in schema was necessary to avoid misunderstanding when calling downstream services(since all of them wait for the same data to process). In overall, schema contained all necessary information relevant to order. Items to be ordered were nested as array objects in _items_ fields, each contained required fields for the order to be processed.

## Integration Patterns Used

- Downstream service failed at the initial phase, because AJV date-time support was missing. Eventually this problem was resolved by adding correct ajv formats: addFormats(ajv);
- When testing first problem emerged which stated that pricing API is not available. Problem was resolved by making small adjustments in mock-api server.js: moving /health endpoint above _app.use(authenticate)_ line.
- In _run-tests.sh_ file there is function send*and_verify (called when testing different order types). So, the problem emerged when b2b service was tested, since inside the function header Content-Type was always assigned to \_application/json,* thus post request was parsing it by default into JSON format, when had to be parsed into XML. In _flows.json_, b2b POST request property _skipBodyParsing: false_ was replaced with _skipBodyParsing: true,_ ensuring raw data (Buffer) as an output. Then one function in Node-RED was added which handled this Buffer response and converted it into string allowing to work with XML.
- Also, when body was with {"orderType":"wholesale"} while testing new mistake occurred, since flow didn't get to http response and didn't give end-user any return just loading. This was caused because check for _items.length_ was omitted, however, fixed later on.