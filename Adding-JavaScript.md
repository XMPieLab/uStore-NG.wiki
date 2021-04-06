There are several 3rd party tools that can be added to a website by including a JavaScript library and adding a snippet of code to every page in the site. These types of tools can provide additional functionality, for example to add tracking or reporting, a chat service, social media feeds, mapping, animation, and much more. 

You can add these type of JavaScript libraries to your uStore NG Theme by using this process:

### Process

1. Set up your development environment as [described here.](https://github.com/XMPieLab/uStore-NG/wiki/Getting-started)
2. Download the 3rd party JavaSscript library and add it to the theme in this folder: /src/ustore-internal/static
3. To add the library into the &lt;head&gt; tag of every page in the uStore Theme, edit this file: /src/pages/_document.js 
4. Test your code while in development mode by running the local webserver.
5. Publish the new theme as [described here.](https://github.com/XMPieLab/uStore-NG/wiki/Publishing-the-theme)

### Training video 

For a detailed example, watch the [Adding a chat service to your theme](https://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=027de94d-da54-43d9-ac1e-3e4e40f64af6) video on XMPie Campus.