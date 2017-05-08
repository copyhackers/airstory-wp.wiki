For developers, the Airstory WordPress plugin contains a number of [actions and filters that can be used to modify its default behavior](https://codex.wordpress.org/Plugin_API).

## Action: airstory_register_connection

Fires when a connection between WordPress and Airstory has been established successfully.

<dl>
<dt>(int) $user_id</dt>
<dd>The ID of the user that has connected</dd>
<dt>(string) $connection_id</dt>
<dd>The UUID of the connection within Airstory.</dd>
<dt>(array) $target</dt>
<dd>The information sent to create the target within Airstory: site name, callback URL, and the WordPress user ID.</dd>
</dl>

## Action: airstory_update_connection

Fires when a connection between WordPress and Airstory has been updated successfully. This action works exactly the same as `airstory_register_connection`, but fires when a connection is *updated* instead of when it's first established.

<dl>
<dt>(int) $user_id</dt>
<dd>The ID of the user that has connected</dd>
<dt>(string) $connection_id</dt>
<dd>The UUID of the connection within Airstory.</dd>
<dt>(array) $target</dt>
<dd>The information sent to create the target within Airstory: site name, callback URL, and the WordPress user ID.</dd>
</dl>

## Action: airstory_update_connection

Fires when a connection between WordPress and Airstory has been removed successfully. This action works exactly the same as `airstory_register_connection`, but fires when a connection is *removed* instead of when it's first established.

<dl>
<dt>(int) $user_id</dt>
<dd>The ID of the user that has disconnected</dd>
<dt>(string) $connection_id</dt>
<dd>The UUID of the old connection within Airstory.</dd>
<dt>(array) $target</dt>
</dl>

## Action: airstory_update_all_connections

This action passes no arguments to the callback, but triggers an asynchronous task that iterates through all connected users and refreshes their connection.

## Action: airstory_import_post

Fires after an Airstory post has been successfully inserted into WordPress.

<dl>
<dt>(int) $post_id</dt>
<dd>The ID of the newly-created post.</dd>
</dl>

## Action: airstory_update_post

Fires after an Airstory post has been successfully updated within WordPress.

<dl>
<dt>(int) $post_id</dt>
<dd>The ID of the updated post.</dd>
</dl>

## Action: airstory_user_connect

Fires when a user has connected their account to Airstory.

<dl>
<dt>(int) $user_id</dt>
<dd>The ID of the user that just connected.</dd>
</dl>

### Example
```php
/**
 * Notify the site admin when an author connects to Airstory.
 *
 * @param int $user_id The ID of the user that just connected.
 */
function mytheme_notify_admin_of_airstory_connection( $user_id ) {
  $admin_email = get_option( 'admin_email' );
  $author      = get_user_by( 'ID', $user_id );
  $message     = sprintf( __( 'Author %s has connected to Airstory!', 'my-theme' ), $author->displayname );

  wp_mail( $admin_email, __( 'New Airstory connection', 'my-theme' ), $message );
}
add_action( 'airstory_user_connect', 'mytheme_notify_admin_of_airstory_connection' );
```

## Action: airstory_user_disconnect

Fires when a user has disconnected their account from Airstory. This is the inverse of `airstory_user_connect`.

<dl>
<dt>(int) $user_id</dt>
<dd>The ID of the user that just disconnected.</dd>
</dl>


## Filter: airstory_before_insert_content

This filter is applied to the Airstory document content before inserting it into the [`wp_insert_post()`](https://developer.wordpress.org/reference/functions/wp_insert_post/) array.

<dl>
	<dt>(string) $document</dt>
	<dd>The compiled, HTML response from Airstory.</dd>
</dl>


## Filter: airstory_before_insert_post

Filter arguments for new posts from Airstory before they're inserted into the database. For a full list of available parameters, please [see `wp_insert_post()`](https://developer.wordpress.org/reference/functions/wp_insert_post/#parameters).

<dl>
	<dt>(array) $post</dt>
	<dd>An array of arguments for wp_insert_post().</dd>
</dl>

### Example

```php
/**
 * Set the default post status for Airstory posts to "pending".
 *
 * @param array $post An array of arguments for wp_insert_post().
 * @return array The filtered $post array.
 */
function mytheme_set_airstory_post_status( $post ) {
	$post['post_status'] = 'pending';

	return $post;
}
add_filter( 'airstory_before_insert_post', 'mytheme_set_airstory_post_status' );
```

## Filter: airstory_get_current_draft

Filters the WP_Query arguments used to determine if a post has already been imported (as a draft) into WordPress.

<dl>
<dt>(array) $query_args</dt>
<dd>WP_Query arguments to find a matching draft.</dd>
<dt>(array) $defaults</dt>
<dd>Default WP_Query arguments, for reference; the <code>$query_args</code> array will be merged with the defaults via <a href="https://developer.wordpress.org/reference/functions/wp_parse_args/"><code>wp_parse_args()</code></a>.</dd>
</dl>

### Example

```php
/**
 * Allow Airstory to update published WordPress posts.
 *
 * @param array $query_args WP_Query arguments to find a matching draft.
 * @return array The filtered $query_args array.
 */
function mytheme_allow_airstory_to_update_any_post( $query_args ) {
  $query_args['post_status'] = 'any';

  return $query_args;
}
add_filter( 'airstory_get_current_draft', 'mytheme_allow_airstory_to_update_any_post' );
```