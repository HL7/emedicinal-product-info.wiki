# List of updates planned for v1.1.0 of this IG:
**Administrative Updates**
* Narrative text updates to increase clarity and understanding of ePI
* Style updates (e.g., tables borders and text spacing)
* Update best practice section on XHTML constraints (e.g., table errors)
* Update best practice section to explain how to handle images (i.e., contained with extension)
* update the Steps to Create diagrams to properly show how to handle images.
* Clarify that this IG is the minimal requirements and a framework for all ePIs in the world (EMA, US, Brazil, Malaysia, Jordan). And how to handle region specific requirements or extensions
* Clarify how to assign and use ids vs identifiers
* Profile updates
* Add best practices for working with Arabic
* Add capability statement for the server side components reflecting what can actually be expected from a client side perspective
* Add standard URL for extensions; e.g., hl7.org/fhir/uv/emedicinal-product-info/extension/dummyValidationLink

**Profile Updates**
* Maintain alignment with EMA and IDMP where needed
* Alignment with JFDA
* Move Language from Bundle to Composition
* Add support for product images to the manufactured item
* Composition parent section changes from 0..* to 1..1 since Bundles should only contain one document with a single parent section and many subsections.
* Composition child section changes from 0..* to 1..* since there must be at least one child section in any ePI document

**Sample Data**
* Add at least one example for each element of the QRD templates (SmPC, Label and Package Leaflet)
* More detailed product information (e.g., pack layers, reconstituted product, kit or combo product). Reuse UNICOM examples.


# List of updates under consideration for a future version of this IG
* Medical Devices
* Veterinary Drugs
* Terminology examples and regional requirements