# pfSense dashboard widget

For the moment, the dashboard widget and supporting files must be manually installed on your pfSense instance. pfSense package to be submitted. Until then, installation requires copying the contents of the pfSense/www folder. 
If you have SSH access configured on the pfSense box, installation is as easy as running the following command from a bash terminal. Installation of the widget should not modify or overwrite any existing, standard pfSense files.

The dashboard widget targets and has been tested on pfSense+ version 23.0.5.1. It may work on other versions, but this has not been tested. The widget is comprised of PHP AJAX and supporting JavaScript packages.

```
./scripts/update_pfsense.sh <username>@<host>
```

Once the files have been copied, the widget can be added to the dashboard by navigating to the pfSense dashboard, expanding the "Available Widgets" panel and then selecting the 'IP2Location' widget. If the "Available Widgets" panel is not visible, navigate to System -> General Setup -> webConfigurator -> Associated Panels Show/Hide and ensure that the checkbox for "Available Widgets" is checked. 

