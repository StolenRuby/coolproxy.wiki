This project is a continuation of GridProxy. Many features from GridClient have been ported into GridProxy (there are still lots to go) making it easy for those familiar with OpenMetaverse to begin making plugins. Cool Proxy is specifically the GUI application provided that uses GridProxy.

# Cool Proxy GUI
The Cool Proxy GUI allows plugins to add extra options and GUI. Including but not limited to the Avatar Tracker, Region Tracker, ToolBox, Asset Loggers, System Tray Menu and Settings tabs. Using the included GUI is not a requirement for GridProxy, it is just to facilitate basic plugin creation and, you can make your own program that uses GridProxy if it doesn't serve your needs.

![CoolProxy_HoSuF5lVZq](https://user-images.githubusercontent.com/26614880/192110093-b8da8c3c-e87f-4797-9834-efd331e422a6.png)

# Creating Plugins

A Plugin needs to inherit the CoolProxyPlugin base class and contain a constructor that receives a reference to CoolProxyFrame. 

CoolProxyFrame is based on the ProxyFrame class and functions much the same as GridClient. This is how you add handlers, as well as call built-in functions.

Using the reference to CoolProxyFrame, you can request and register interfaces. This is how plugins can access each other. In this example, the plugin requests the IGUI interface and uses it to add a button to the toolbox.

```c#
namespace CoolProxy.Plugins.ExamplePlugin
{
    public class ExamplePlugin : CoolProxyPlugin
    {
        private CoolProxyFrame Proxy;

        public ExamplePlugin(CoolProxyFrame frame)
        {
            Proxy = frame;

            IGUI gui = Proxy.RequestModuleInterface<IGUI>();

            gui.AddToolButton("Example", "Test Button", OnClickTestButton);
        }

        private void OnClickTestButton(object sender, EventArgs e)
        {
            Proxy.SayToUser("Hello world!");
        }
    }
}
```

