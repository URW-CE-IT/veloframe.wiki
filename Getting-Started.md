# Getting Started

Welcome to WebFramework, a minimalist PHP framework designed for rapid and scalable website development. This guide will help you set up and run your first project using WebFramework.

## Prerequisites

* PHP version 7 or higher
* Apache2 Web Server (with mod-rewrite)

## Installation

Clone the repository (`git clone https://github.com/URW-CE-IT/webframework.git`) or download it as a ZIP File and extract it to your project directory.
This repository includes the necessary WebFramework source (inside WebFramework/) as well as a small and simple example setup. If you want to set up a new project without the given example setup, follow the instructions below.

## Setting up a WebFramework Project manually

### Project Structure

A WebFramework Project uses the following Project Structure:
```
├── index.php (Main Project Index)
├── .htaccess (Necessary to Rewrite all Requests to Index)
├── pages
│   └── (Include your Page Controllers here)
├── templates
│   ├── components
│   │   ├── (Your Template Components as .htm files here)
│   ├── (Your Templates as .htm files here)
└── WebFramework (WebFramework classes and dependencies)
```

### Setting up your Project Index
To ensure that all requests are properly handled by your index.php, you will first have to create a .htaccess file.
Below is a basic .htaccess File which rewrites all requests from the root directory of a domain to the project index and allows bypasses for Requests to `img`, `css` and `js` Folders.
```
RewriteEngine On
# Please change the RewriteBase to the Base Directory of your public domain path to WebFramework (e.G. example.org/webframework/ -> RewriteBase /webframework/)
RewriteBase /

# Exclude requests for img, css, and js directories
RewriteRule ^(img|css|js)/(.*)$ - [L]

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

RewriteRule ^(.*)$ index.php?rpath=$1 [QSA,L]
```

To include the WebFramework dependencies in your index.php, you can include the autoload.php file in the WebFramework/ directory.
`include_once("WebFramework/autoload.php");`

WebFramework requires the following three constants to be set:
* `PROJ_DIR`, which is set to the Project root directory, in order for the Template Engine to be able to find your resource files
* `DEBUG`, which defines the WebFramework debug level (0 for no debug info, 2 for most detailed)
* `ALLOW_INLINE_COMPONENTS`, which can be used to enable (TRUE) or disable (FALSE) inline template component processing. Can be disabled if inline processing is not required and high performance is crucial.

All Pages need to be registered with their respective URI in a RoutingHandler by calling the register() function and passing the respective page controller.
The request URI can then finally be handed to the handle() function of the RoutingHandler. The RoutingHandler will select the correct page controller to handle the request and return the rendered HTML to be output.
```
$path = "index";
if(isset($_GET["rpath"])){
    $path = $_GET["rpath"];
}

$rh = new WF\RoutingHandler();

$rh->register("index", new IndexHandler());

echo $rh->handle($path);
```

