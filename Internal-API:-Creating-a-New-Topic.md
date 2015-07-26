## Background
This platform is a collection of apps, most of which manipulate a TopicMap served by [BacksideServlet](https://github.com/KnowledgeGarden/BacksideServlet). This platform includes an app: **topicmap**, which provides all of the functions necessary for any other app to use the TopicMap.

The general idea is to create topics, and to create relations among those topics.  Below, we take a look at a small body of code created to test the function of creating a new instance node -- a topic which is an instance of another topic.

The process is simple:<br/>
1. Use TopicMapModel (tmprovider) to create and submit a node shell to BacksideServlet, which will return the full JSON version of the topic it made from the shell. You are then free to add features to that topic and send it back to the TopicMap with tmprovider.updateTopic();

## Example

The feature **tmprovider **has been injected into this app's controller.

//get the NodeModel for creation of topic nodes<br/>
var nodeModel = tmProvider.getNodeModel();<br/>
//create an instanceNode<br/>
tmprovider.submitNewInstanceTopic("AngTestClass2", "ClassType", "jackpark",<br/>
         "My test topic", "Created to test the AngularApp code", "en",<br/>
         "/images/cogwheel.png", "/images/cogwheel.sm.png", "F", userIP, function(err, result) {<br/>

    //BacksideServlet has converted the shell to a full Node object in the TopicMap and returned it<br/>
    // here.<br/>
     console.log("HAH "+err+" | "+JSON.stringify(result));<br/>
    //HAH null | {"rMsg":"ok","rToken":"","cargo":{"crDt":"2015-07-25T18:54:17-07:00","trCl":["ClassType"],<br/>
    //"crtr":"jackpark",<br/>
    // "lox":"AngTestClass2","sIco":"/images/cogwheel.sm.png","isPrv":"false","_ver":"1437875657385",<br/>
    // "lEdDt":"2015-07-25T18:54:17-07:00","details":["Created to test the AngularApp code"],<br/>
    // "label":["My test topic"],"lIco":"/images/cogwheel.png","inOf":"ClassType"}}<br/>
});<br/>