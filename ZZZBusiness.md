Type | Name | Description
--- | --- | ---
string | Name | The name of the business.
Guid | BusinessId | The business ID.
Guid | OrganizationId | The ID of the organization that is authorized to administrate this business record.
string | ThumbnailImageUrl |The URL of a small image that represents the business. Used by applications in lists  of businesses.
`IEnumerable<string>` | Tags |Tags associated with the business.
`IEnumerable<LocationRef>` | LocationRefs |The locations in the collection.
double | Distance | 