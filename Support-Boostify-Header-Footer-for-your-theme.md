If you are a theme developer, you can support for Boostify Header Footer easily!

The main idea here is allowing the plugin to render the header/footer to replace the default header footer of the theme.

#### Removing the Unsupported theme warning from the Admin
In **your-theme/functions.php** file, add the code below to the function that use after_setup_theme() hook
```php
add_theme_support( 'boostify-header-footer' );
```
If you use **child theme**, add the code below to child-theme/functions.php
```php
function boostify_header_footer_support() {
	add_theme_support( 'boostify-header-footer' );
}

add_action( 'after_setup_theme', 'boostify_header_footer_support' );
```
#### Support Custom Header
In **header.php** file you can add the code below to render the custom header from the plugin 
```php
<?php if (  function_exists( 'boostify_header_active' ) && boostify_header_active() == true ): ?>
	<?php echo boostify_get_header_template(); //Custom header ?>
<?php else: ?>
     <!-- Header of theme -->
<?php endif; ?>
```

#### Support Custom Footer
In **footer.php** file you can add the code below to render the custom header from the plugin 
```php
<?php if (  function_exists( 'boostify_footer_active' ) && boostify_footer_active() == true ): ?>
	<?php echo boostify_get_footer_template(); //Custom footer ?>
<?php else: ?>
     <!-- Footer of theme -->
<?php endif; ?>
```
