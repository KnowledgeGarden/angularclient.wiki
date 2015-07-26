## Background
This platform is a collection of apps, most of which manipulate a TopicMap served by [BacksideServlet](https://github.com/KnowledgeGarden/BacksideServlet). This platform includes an app: **topicmap**, which provides all of the functions necessary for any other app to use the TopicMap.

The general idea is to create topics, and to create relations among those topics.  Below, we take a look at a small body of code created to test the function of creating a new instance node -- a topic which is an instance of another topic.

The process is simple:
1. Use NodeModel (nodemodel.js) which is fetched from the TopicMapModel (topicmapmodel.js --> tmprovider) to craft either an _instance_ or a _subClass _node **shell**. That process involves knowing the topics identifier -- called a locator, or submitting null for that value, and knowing the topics icons, both large and small, which are in the /images directory.
2. Use TopicMapModel (tmprovider) to submit that node shell to BacksideServlet, which will return the full JSON version of the topic it made from the shell. You are then free to add features to that topic and send it back to the TopicMap with tmprovider.putTopic();

## Example

The feature **tmprovider **has been injected into this app's controller.

//get the NodeModel for creation of topic nodes<br/>
var nodeModel = tmProvider.getNodeModel();<br/>
//create an instanceNode<br/>
var topic = nodeModel.newInstanceNode("AngTestClass2", "ClassType", "jackpark",<br/>
         "My test topic", "Created to test the AngularApp code", "en",<br/>
         "/images/cogwheel.png", "/images/cogwheel.sm.png", "F");<br/>
//here's what it returned: a JSON object which represents a shell topic<br/>
console.log("TEST1 "+JSON.stringify(topic));<br/>
//TEST1 {"Locator":"AngTestClass2","uName":"jackpark","Lang":"en","Label":"My test topic",<br/>
// "Details":"Created to test the AngularApp code","LiP":"/images/cogwheel.png",<br/>
// "SiP":"/images/cogwheel.sm.png","IsPvt":"F","SType":"ClassType"}<br/>

//use the tmprovider to send that shell to BacksideServlet<br/>
tmprovider.submitNewInstanceTopic(topic, "jackpark", userIP, function(err, result) {<br/>

    //BacksideServlet has converted the shell to a full Node object in the TopicMap and returned it<br/>
    // here.<br/>
     console.log("HAH "+err+" | "+JSON.stringify(result));<br/>
    //HAH null | {"rMsg":"ok","rToken":"","cargo":{"crDt":"2015-07-25T18:54:17-07:00","trCl":["ClassType"],<br/>
    //"crtr":"jackpark",<br/>
    // "lox":"AngTestClass2","sIco":"/images/cogwheel.sm.png","isPrv":"false","_ver":"1437875657385",<br/>
    // "lEdDt":"2015-07-25T18:54:17-07:00","details":["Created to test the AngularApp code"],<br/>
    // "label":["My test topic"],"lIco":"/images/cogwheel.png","inOf":"ClassType"}}<br/>
});<br/>