The [[Client]] class provides a high-level interface for uploading songs
to Google Play. Its methods return instances of the [[Operation]] class;
see its documentation for how the return value is to be used. The
operations use certain functions of the lower-level [[protocol]]
namespace internally; see their documentation for possible `error` event
values.

# new Client(id, token) <a name="constructor"/>

Returns a new [[Client]] instance.

`id` is an arbitrary string that serves as the client's identifier. It
must be (near-)unique on Google's side, so pick it reasonably randomly.

`token` is a valid OAuth 2.0 token that is associated with the Google
Account whose Google Play Music library you intend to manage. One of its
scopes must be `https://www.googleapis.com/auth/musicmanager`.

The arguments can be later accessed and set through the `id` and `token`
properties of a [[Client]] instance. Though changing the `id` of a
client is largely pointless, OAuth tokens have a lifetime of roughly an
hour, so updating the `token` becomes necessary for long-lived
instances.

# Client#register(name) <a name="register"/>

Uses [[protocol#upAuth]] to register the client under the given `name`.
This must be done before the [[Client]] can be used for anything else.

# Client#upload(files) <a name="upload"/>

Uploads the given `files` to Google Play Music. `files` is a
[[window#Array]] or array-like collection of [[window#File]] objects.
Uses [[protocol#readMetadata]], [[protocol#uploadMetadatas]],
[[protocol#uploadSamples]] and [[protocol#getUploadSession]] internally.

[[Client#upload]] emits the following events in addition to the [[Operation]]
defaults:

*metadata-start(file):*
Emitted when the operation starts parsing the metadata of a `file`.

*metadata-end(file, metadata, image):*
Emitted when the operation is done parsing the metadata of a `file`.
See [[protocol#readMetadata]] for the format of the `metadata` and
`image` parameters.

*metadata-upload():*
Emitted when the operation starts uploading the metadata to Google
servers.

*status(file, status):*
Emitted when a response for the metadata of a `file` is received.
`status` is the name of one of the return codes returned by
[[protocol#uploadMetadatas]].

*upload-start(file):*
Emitted when the operation requests an upload session for a `file`.

*progress(file, event):*
Emitted whenever there is progress in the upload of a `file`. `event`
is a [[window#ProgressEvent]] instance.

*upload-end(file):*
Emitted when a `file` is done uploading.
