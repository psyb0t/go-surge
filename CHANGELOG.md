# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.12.0, 2026-12-24

- Breaking: added `AccountBrandVerified`, `AccountBrandVerifiedWithBody`, `AccountBrandVerificationFailed` and `AccountBrandVerificationFailedWithBody` to `WebhookInitiatorInterface`. Custom types or mocks that implement this interface must add the new methods. Code that only uses `WebhookInitiator` needs no change.
- Added the `account.brand_verified` webhook event: `AccountBrandVerifiedEvent` with `AccountId`, `Data` (`AccountId`, `Failures`, `Status`), `Id`, `Timestamp` and `Type`.
- Added the `account.brand_verification_failed` webhook event: `AccountBrandVerificationFailedEvent` with the same fields. Each entry in `Failures` has `Code` and `Description`.
- Added the enums `AccountBrandVerifiedEventType`, `AccountBrandVerifiedEventDataStatus` (`verified`), `AccountBrandVerificationFailedEventType` and `AccountBrandVerificationFailedEventDataStatus` (`failed`), each with a `Valid` method, and the aliases `AccountBrandVerifiedJSONRequestBody` and `AccountBrandVerificationFailedJSONRequestBody`.
- Added `WebhookInitiator.AccountBrandVerified`, `AccountBrandVerifiedWithBody`, `AccountBrandVerificationFailed` and `AccountBrandVerificationFailedWithBody`, with the request builders `NewAccountBrandVerifiedWebhookRequest`, `NewAccountBrandVerificationFailedWebhookRequest` and their `WithBody` variants.
- Added `AvailablePhoneNumber.City` and `AvailablePhoneNumber.Region` (`*string`, JSON `city` and `region`): the location of the number's prefix, or null if unknown. Code that builds `AvailablePhoneNumber` with unkeyed literals must add the new fields.
- Updated the `AvailablePhoneNumber` and `AvailablePhoneNumberList` doc examples to include `city` and `region`.

## v0.11.0, 2026-12-23

- Breaking: added `MessageRead` and `MessageReadWithBody` to `WebhookInitiatorInterface`. Custom types or mocks that implement this interface must add the new methods. Code that only uses `WebhookInitiator` needs no change.
- Added the `message.read` webhook event: `MessageReadEvent` with `AccountId`, `Data` (`Id`, `ReadAt`), `Id`, `Timestamp` and `Type`.
- Added `MessageReadEventType`, the value `MessageReadEventTypeMessageRead` and its `Valid` method, and the alias `MessageReadJSONRequestBody`.
- Added `WebhookInitiator.MessageRead` and `WebhookInitiator.MessageReadWithBody`, with the request builders `NewMessageReadWebhookRequest` and `NewMessageReadWebhookRequestWithBody`.

## v0.10.0, 2026-12-21

- Breaking: added `CreateVoiceHandler`, `CreateVoiceHandlerWithBody`, `GetVoiceHandler`, `UpdateVoiceHandler`, `UpdateVoiceHandlerWithBody` and `RotateVoiceHandlerSecret` to `ClientInterface`, and the six matching `WithResponse` methods to `ClientWithResponsesInterface`. Custom types or mocks that implement these interfaces must add the new methods. Code that only uses `Client` and `ClientWithResponses` needs no change.
- Added the voice handler operations on `Client` and `ClientWithResponses`: `POST /voice_handlers` (`CreateVoiceHandler`), `GET /voice_handlers/{id}` (`GetVoiceHandler`), `PATCH /voice_handlers/{id}` (`UpdateVoiceHandler`) and `POST /voice_handlers/{id}/rotate_secret` (`RotateVoiceHandlerSecret`), each with a `WithResponse` variant and a `WithBody` variant where the request has a body.
- Added the request builders `NewCreateVoiceHandlerRequest`, `NewCreateVoiceHandlerRequestWithBody`, `NewGetVoiceHandlerRequest`, `NewUpdateVoiceHandlerRequest`, `NewUpdateVoiceHandlerRequestWithBody` and `NewRotateVoiceHandlerSecretRequest`, the parsers `ParseCreateVoiceHandlerResponse`, `ParseGetVoiceHandlerResponse`, `ParseUpdateVoiceHandlerResponse` and `ParseRotateVoiceHandlerSecretResponse`, and the response types `CreateVoiceHandlerResponse`, `GetVoiceHandlerResponse`, `UpdateVoiceHandlerResponse` and `RotateVoiceHandlerSecretResponse`.
- Added the models `VoiceHandler` (`Id`, `Url`, `Method`, `FallbackUrl`, `SigningSecret`), `VoiceHandlerParams`, `VoiceHandlerUpdateParams` and the aliases `CreateVoiceHandlerJSONRequestBody` and `UpdateVoiceHandlerJSONRequestBody`. `SigningSecret` is only returned at creation and rotation.
- Added the method enums `VoiceHandlerMethod`, `VoiceHandlerParamsMethod` and `VoiceHandlerUpdateParamsMethod` with the values `get` and `post` and a `Valid` method each.
- Added `PhoneNumber.VoiceHandlerId` and `PhoneNumberUpdateParams.VoiceHandlerId` (`*string`, JSON `voice_handler_id`). Setting it on an update routes calls to the handler, and null disconnects it.

## v0.9.1, 2026-12-13

- Added the `Id` field (`string`, JSON `id`) to every webhook event type: `CallEndedEvent`, `CallFlowEventCreatedEvent`, `CallerIdNameSubmittedEvent`, `CallerIdNameApprovedEvent`, `CallerIdNameRejectedEvent`, `CampaignSubmittedEvent`, `CampaignApprovedEvent`, `CampaignRejectedEvent`, `CampaignWarningEvent`, `ContactOptedInEvent`, `ContactOptedOutEvent`, `ConversationCreatedEvent`, `LinkFollowedEvent`, `MessageSentEvent`, `MessageDeliveredEvent`, `MessageFailedEvent`, `MessageReceivedEvent`, `NumberImportFailedEvent`, `PhoneNumberAttachedToCampaignEvent`, `PhoneNumberImportedEvent`, `RecordingCompletedEvent` and `VoicemailReceivedEvent`.
- The event `Id` matches the `webhook-id` header and stays the same across retries and replays, so callers can use it to deduplicate deliveries.
- Updated the example payloads in the docs for these event types to include an `id` such as `evt_01jav96823f9x9054d6gyzpp16`.
- No removed or renamed API. Code that builds these structs with unkeyed literals must add the new field.

## v0.9.0, 2026-12-12

- Breaking: added `RemoveContactFromAudience` to the `ClientInterface` interface and `RemoveContactFromAudienceWithResponse` to `ClientWithResponsesInterface`. Custom types or mocks that implement these interfaces must add the new methods.
- Added `(*Client).RemoveContactFromAudience` and `(*ClientWithResponses).RemoveContactFromAudienceWithResponse`. They call `DELETE /audiences/{audience_id}/contacts/{contact_id}` and remove a contact from a manual audience. The contact stays in the account.
- Added `NewRemoveContactFromAudienceRequest`, `ParseRemoveContactFromAudienceResponse` and the `RemoveContactFromAudienceResponse` type.

## v0.8.1, 2026-12-11

- Raised the `go` directive in `go.mod` from 1.26.11 to 1.26.12. Consumers now need Go 1.26.12 or newer.
- The Go 1.26.12 toolchain fixes three standard library `govulncheck` findings, such as GO-2026-7049 in `net/http`.
- Updated `Dockerfile.dev` to the `golang:1.26.12-trixie` image and the setup reference to name Go 1.26.12.
- No exported API changes.

## v0.8.0, 2026-12-10

- Breaking: removed the `rcs` sender type again: `ConversationPhoneNumberTypeRcs`, `PhoneNumberTypeRcs`, `PhoneNumberAttachedToCampaignEventDataTypeRcs` and `PhoneNumberImportedEventDataTypeRcs`. Code that references these constants must stop using them.
- The `Valid` method on `ConversationPhoneNumberType`, `PhoneNumberType`, `PhoneNumberAttachedToCampaignEventDataType` and `PhoneNumberImportedEventDataType` no longer accepts `rcs`.
- Updated the docs for `BlastParams.From` and `MessageParams1.From`: the sender is an E.164 number or a Surge phone number id, with no mention of RCS.
- Updated the docs for the `Number` and `Type` fields on `ConversationPhoneNumber` and `PhoneNumber`, and for `ConversationPhoneNumberType`, to drop RCS senders.

## v0.7.0, 2026-12-08

- Added the `caller_id_name.submitted`, `caller_id_name.approved` and `caller_id_name.rejected` webhook events: `CallerIdNameSubmittedEvent`, `CallerIdNameApprovedEvent` and `CallerIdNameRejectedEvent`. Each has `AccountId`, `Data` (`DisplayName`, `Id`, `Status`), `Timestamp` and `Type`.
- Added the event type and status enums with their `Valid` methods: `CallerIdNameSubmittedEventType`, `CallerIdNameApprovedEventType`, `CallerIdNameRejectedEventType`, `CallerIdNameSubmittedEventDataStatus` (`in_review`), `CallerIdNameApprovedEventDataStatus` and `CallerIdNameRejectedEventDataStatus`, and the aliases `CallerIdNameSubmittedJSONRequestBody`, `CallerIdNameApprovedJSONRequestBody` and `CallerIdNameRejectedJSONRequestBody`.
- Added `WebhookInitiator.CallerIdNameSubmitted`, `CallerIdNameApproved` and `CallerIdNameRejected`, each with a `WithBody` variant, and the request builders `NewCallerIdNameSubmittedWebhookRequest`, `NewCallerIdNameApprovedWebhookRequest` and `NewCallerIdNameRejectedWebhookRequest`, each with a `WithBody` variant.
- Added the `rcs` sender type: `ConversationPhoneNumberTypeRcs`, `PhoneNumberTypeRcs`, `PhoneNumberAttachedToCampaignEventDataTypeRcs` and `PhoneNumberImportedEventDataTypeRcs`. Each type's `Valid` method now accepts `rcs`.
- Updated the docs for `BlastParams.From` and the `Number` and `Type` fields on the phone number types to mention RCS senders.
- Breaking: `WebhookInitiatorInterface` has the six new methods `CallerIdNameSubmitted`, `CallerIdNameApproved`, `CallerIdNameRejected` and their `WithBody` variants. Custom implementations of the interface must add them. Code that only uses `WebhookInitiator` is not affected.

## v0.6.0, 2026-12-03

- Added the `number_import.failed` webhook event: `NumberImportFailedEvent` with `AccountId`, `Data` (`FailureReason`, `Id`, `PhoneNumbers`), `Timestamp` and `Type`.
- Added `NumberImportFailedEventType`, the value `NumberImportFailedEventTypeNumberImportFailed` and its `Valid` method, and the alias `NumberImportFailedJSONRequestBody`.
- Added `WebhookInitiator.NumberImportFailed` and `WebhookInitiator.NumberImportFailedWithBody`, with the request builders `NewNumberImportFailedWebhookRequest` and `NewNumberImportFailedWebhookRequestWithBody`.
- Breaking: `WebhookInitiatorInterface` has the new methods `NumberImportFailed` and `NumberImportFailedWithBody`. Custom implementations of the interface must add them. Code that only uses `WebhookInitiator` is not affected.

## v0.5.3, 2026-11-30

- Updated the docs for `UserParams.PhotoUrl`: it must be an HTTPS URL on port 443 with a public host and no credentials, and `null` clears the user's avatar.
- Updated the docs for `UpdateUser`, `UpdateUserWithBody`, `UpdateUserWithResponse` and `UpdateUserWithBodyWithResponse`, and the matching `ClientInterface` and `ClientWithResponsesInterface` methods: the endpoint validates every submitted `photo_url`, including one already stored on the user. Omit `photo_url` to keep the current avatar.
- Changed the `User` and `UserParams` examples to use `https://images.example.com/avatars/brian.jpg` as the photo URL.

## v0.5.2, 2026-11-28

- Added `PhoneNumber.CallerIdNameId` (`*string`, JSON `caller_id_name_id`): the outbound caller ID name registration ID (`cin_...`), or null if unassigned.
- Added `PhoneNumberUpdateParams.CallerIdNameId`, so callers can set the caller ID name registration on a phone number update.
- Updated the `PhoneNumber` examples in the docs for the phone number events and `PhoneNumberList` to include `caller_id_name_id`.

## v0.5.1, 2026-11-25

- Added the `alphanumeric` sender type: `ConversationPhoneNumberTypeAlphanumeric`, `PhoneNumberTypeAlphanumeric`, `PhoneNumberAttachedToCampaignEventDataTypeAlphanumeric` and `PhoneNumberImportedEventDataTypeAlphanumeric`. Each type's `Valid` method now accepts `alphanumeric`.
- Updated the docs for `BlastParams.From`, the `Number` and `Type` fields on `ConversationPhoneNumber`, `PhoneNumber` and the phone number event data types: a number can now be an E.164 number, a short code or an alphanumeric sender ID.

## v0.5.0, 2026-11-18

- Breaking: `ListAvailablePhoneNumbersParams.Type` is now `*ListAvailablePhoneNumbersParamsType` and optional. Callers that set it must pass a pointer. `NewListAvailablePhoneNumbersRequest` sends the `type` query parameter only when it is set.
- Added Australia support: `AvailablePhoneNumberCountryAU` and `ListAvailablePhoneNumbersParamsCountryAU`.
- Added the `mobile` number type: `AvailablePhoneNumberTypeMobile`, `ListAvailablePhoneNumbersParamsTypeMobile` and `PhoneNumberPurchaseParamsTypeMobile`.
- Added `PhoneNumberPurchaseParams.Country` with the new type `PhoneNumberPurchaseParamsCountry` and the values `PhoneNumberPurchaseParamsCountryAU`, `PhoneNumberPurchaseParamsCountryCA` and `PhoneNumberPurchaseParamsCountryUS`. Each has a `Valid` method.
- Updated the docs for `PhoneNumberPurchaseParams`, `AvailablePhoneNumber.Type` and `ListAvailablePhoneNumbers`: AU needs an approved Australia registration, and the purchase type defaults to mobile for AU.

## v0.4.0, 2026-11-13

- Added the blocked contact operations: `GET /accounts/{account_id}/blocked_contacts` (`Client.ListBlockedContacts`), `POST /accounts/{account_id}/blocked_contacts` (`Client.CreateBlockedContact`, `Client.CreateBlockedContactWithBody`) and `DELETE /blocked_contacts/{id}` (`Client.DeleteBlockedContact`).
- Added the matching `ClientWithResponses` methods `ListBlockedContactsWithResponse`, `CreateBlockedContactWithResponse`, `CreateBlockedContactWithBodyWithResponse` and `DeleteBlockedContactWithResponse`, the request builders `NewListBlockedContactsRequest`, `NewCreateBlockedContactRequest`, `NewCreateBlockedContactRequestWithBody` and `NewDeleteBlockedContactRequest`, and the parsers `ParseListBlockedContactsResponse`, `ParseCreateBlockedContactResponse` and `ParseDeleteBlockedContactResponse`.
- Added the models `BlockedContact` (`Id`, `PhoneNumber`, `Reason`, `CreatedAt`), `BlockedContactList`, `BlockedContactParams`, `ListBlockedContactsParams` and `CreateBlockedContactJSONRequestBody`, plus the response types `ListBlockedContactsResponse`, `CreateBlockedContactResponse` and `DeleteBlockedContactResponse`.
- Added the `blocked` call status: `CallEndedEventDataStatusBlocked`, `RecordingCallStatusBlocked`, `RecordingCompletedEventDataCallStatusBlocked` and `VoicemailReceivedEventDataCallStatusBlocked`.
- Added the `canadian_registry_id` identifier type: `OrganizationIdentifierTypeCanadianRegistryId` and `OrganizationParamsIdentifierTypeCanadianRegistryId`.
- Breaking for custom implementations: `ClientInterface` gained `ListBlockedContacts`, `CreateBlockedContact`, `CreateBlockedContactWithBody` and `DeleteBlockedContact`, and `ClientWithResponsesInterface` gained the four matching `WithResponse` methods. Mocks or wrappers that implement either interface must add them. Code that only uses `Client` and `ClientWithResponses` needs no change.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11 and moved the development image to `golang:1.26.11-trixie`. The new toolchain fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck.

## v0.3.0, 2026-11-08

- Added the account usage operation, `GET /accounts/{account_id}/usage`: `Client.RetrieveAccountUsage`, `ClientWithResponses.RetrieveAccountUsageWithResponse`, `NewRetrieveAccountUsageRequest`, `ParseRetrieveAccountUsageResponse` and `RetrieveAccountUsageResponse`. It returns priced usage for an account between `start_time` (inclusive) and `end_time` (exclusive).
- Added `RetrieveAccountUsageParams` with the required `StartTime` and `EndTime` fields (`time.Time`).
- Added the `AccountUsage` model (`StartTime`, `EndTime`, `LineItems`, `Total`) and the `AccountUsageLineItemsCategory` and `AccountUsageLineItemsUnit` string types with their constants.
- Breaking for custom implementations: `ClientInterface` gained `RetrieveAccountUsage` and `ClientWithResponsesInterface` gained `RetrieveAccountUsageWithResponse`. Mocks or wrappers that implement either interface must add the new method. Code that only uses `Client` and `ClientWithResponses` needs no change.

## v0.2.2, 2026-11-05

- Fixed generation for schema type lists containing several non-null primitives, including nullable call-flow metadata. The patch preserves each branch as an anyOf union instead of rejecting the specification.
- Regenerated the client with call-flow-created webhook models and union helpers.

## v0.2.1, 2026-10-31

- Added `Message.CreatedAt` (`*time.Time`), the time the message was added to the conversation. It is null for scheduled messages until they are created. For imported messages it is the original creation time.
- Added a `CreatedAt` field (`time.Time`) to the `Data` payload of `MessageDeliveredEvent`, `MessageFailedEvent`, `MessageReceivedEvent` and `MessageSentEvent`.
- Updated the example payloads in the doc comments of `Message`, `MessageList`, `LinkFollowedEvent` and the four message events to include `created_at`.

## v0.2.0, 2026-10-28

- The client is generated from the spec Surge's API publishes at `https://api.surge.app/openapi.json`. The Stainless-hosted copy of the spec it used before is no longer publicly readable, so scheduled regeneration had stopped.
- Added the four toll-free campaign operations and their models. Nothing was removed.
- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `surge`, a REST client generated with oapi-codegen from Surge's public OpenAPI document (spec version 1.0, OpenAPI 3.1.1). It covers all 41 operations across 25 paths, including accounts, audiences, blasts, campaigns, contacts, messages, phone numbers, recordings, users, tokens and verifications.
- Number fields are `float64` instead of oapi-codegen's default `float32`. All component schemas are retained, including webhook payload models.
- `make generate` reads the current Stainless spec URL from `https://raw.githubusercontent.com/surgeapi/python-sdk/main/.stats.yml`, downloads it, downconverts nullable type lists, constants and schema examples for oapi-codegen, and regenerates the client. The initial source is `https://storage.googleapis.com/stainless-sdk-openapi-specs/surge/surge-ffd563fe3318efc4a305510ec4ae66fea4a32d96ed34abd985b44692edb3535e.yml`. The spec is not committed.
