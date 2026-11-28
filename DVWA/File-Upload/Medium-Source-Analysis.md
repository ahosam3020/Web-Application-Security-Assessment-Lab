# File Upload – Medium – Source Code Analysis

**File:** vulnerabilities/upload/source/medium.php

## Vulnerable Code

```php
$uploaded_type = $_FILES[ 'uploaded' ][ 'type' ];
$uploaded_size = $_FILES[ 'uploaded' ][ 'size' ];

if( ( $uploaded_type == "image/jpeg" || $uploaded_type == "image/png" ) &&
    ( $uploaded_size < 100000 ) ) {

    if( !move_uploaded_file( $_FILES[ 'uploaded' ][ 'tmp_name' ], $target_path ) ) {
        echo '<pre>Your image was not uploaded.</pre>';
    }
    else {
        echo "<pre>{$target_path} succesfully uploaded!</pre>";
    }
}
Why it is Vulnerable
The check relies only on $_FILES['uploaded']['type'], which is controlled by the client and can be easily spoofed (e.g. changing Content-Type to image/jpeg).
No validation of the actual file content (magic bytes).
The uploaded file keeps its original name and is stored in a web-accessible directory.
This allows uploading a PHP web shell by simply modifying the Content-Type header.
Correct Fix
Validate file content using magic bytes or getimagesize().
Use a strict allow-list of extensions.
Store files outside the web root with random names.
Disable script execution in the upload directory.
