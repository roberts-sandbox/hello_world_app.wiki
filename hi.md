The template of a plugin
========================
Plugin data is stored in folder with the name of the plugin. So as to be activated, the plugin should be in the `modules` folder of _awerem-computer_.

```ruby
def yo
   print "Hi"
end
```

```Markdown
plugin_name
 ├ __init__.py
 ├ plugin_name.arm
 ├ plugin_name.py
 ├ ui.html
 ╰ your_own_files
```

```HTML
<!DOCTYPE html>
<html>
    <head>
        <!-- The Theme you choose for your remote, between dark and light -->
        <link rel="stylesheet" type="text/css" href="/resources/css/jquerymobile.nativedroid.light.css" id="jQMnDTheme"/>
        <!-- The color you choose for your remote, between red, blue, purple, orange and yellow -->
        <link rel="stylesheet" type="text/css" href="/resources/css/jquerymobile.nativedroid.color.red.css" id="jQMnDColor"/>
    </head>
    <body>
        <div data-role="page" data-theme="b">
            <div data-role="content">
            <!-- Your content -->
            </div>
        </div>
        <script type="text/javascript">
            <!-- Your script -->
        </script>
    </body>
</html>
```
