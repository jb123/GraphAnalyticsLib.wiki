# GraphAnalyticsLib
First ever - A Graph Analytics Library providing the user with an In-Memory Graph and Graph Analytics Algorithms for analysis, purely written in Javascript, using Javascript's parallel computing capabilities, without any external dependencies.

## Features
* Can be used anywhere Javascript can be executed
* Can be used in React and React Native thus allowing graphs and graph analytics on mobile platforms,IoT as well as browsers or Node.js based frameworks.
* Supports creation and analytics on Multi-graphs
* Allows creation,storing, managing,processing and analyzing graphs using only JS without external dependencies.
* Provides in-built Graph Analytical Algorithms to process and analyze graphs.
* Graph Analytics Algorithms use JavaScript's parallel computing capabilities for optimized execution and faster results(In progress)

## Basic Example

### Graph Creation in browser

        let a = new Node("A");
        let b = new Node("B");
        let c = new Node("C");
        let d = new Node("D");
        let e = new Node("E");
        let f = new Node("F");
        let h = new Node("H");
        let s = new Node("S");
       
        let gr = new Graph("SchoolToHome");

        gr.addNode(a);
        gr.addNode(b);
        gr.addNode(c);
        gr.addNode(d);
        gr.addNode(e);
        gr.addNode(f);
        gr.addNode(h);
        gr.addNode(s);
    
        
        let rel1 = new Relationship(1,"H","C","road",{"cost":5});
        let rel2 = new Relationship(1,"C","H","road",{"cost":5});
        let rel3 = new Relationship(1,"H","A","road",{"cost": 3});
        let rel4 = new Relationship(1,"A","H","road",{"cost":3});
        let rel5 = new Relationship(1,"H","B","road",{"cost":2});
        let rel6 = new Relationship(1,"B","H","road",{"cost":2});
        let rel7 = new Relationship(1,"A","D","road",{"cost":3});
        let rel8 = new Relationship(1,"D","A","road",{"cost":3});
        let rel9 = new Relationship(1,"B","E","road",{"cost":6});
        let rel10 = new Relationship(1,"E","B","road",{"cost":6});
        let rel11 = new Relationship(1,"B","D","road",{"cost":1});
        let rel12 = new Relationship(1,"D","B","road",{"cost":1});
        let rel13 = new Relationship(1,"D","F","road",{"cost":4});
        let rel14 = new Relationship(1,"F","D","road",{"cost":4});
        let rel15 = new Relationship(1,"E","F","road",{"cost":1});
        let rel16 = new Relationship(1,"F","E","road",{"cost":1});
        let rel17 = new Relationship(1,"E","S","road",{"cost":4});
        let rel18 = new Relationship(1,"S","E","road",{"cost":4});
        let rel19 = new Relationship(1,"S","F","road",{"cost":2});
        let rel20 = new Relationship(1,"F","S","road",{"cost":2});
        let rel21 = new Relationship(1,"C","E","road",{"cost":2});
        let rel22 = new Relationship(1,"E","C","road",{"cost":2});

        gr.addRelationship(rel1);
        gr.addRelationship(rel2);
        gr.addRelationship(rel3);
        gr.addRelationship(rel4);
        gr.addRelationship(rel5);
        gr.addRelationship(rel6);
        gr.addRelationship(rel7);
        gr.addRelationship(rel8);
        gr.addRelationship(rel9);
        gr.addRelationship(rel10);
        gr.addRelationship(rel12);
        gr.addRelationship(rel13);
        gr.addRelationship(rel11);
        gr.addRelationship(rel14);
        gr.addRelationship(rel15);
        gr.addRelationship(rel16);
        gr.addRelationship(rel17);
        gr.addRelationship(rel18);
        gr.addRelationship(rel19);
        gr.addRelationship(rel20);
        gr.addRelationship(rel21);
        gr.addRelationship(rel22);

### Performing Analytic Algorithms on the created graph

     GraphAnalyticsLib.printGraph(gr);
        console.log(GraphAnalyticsLib.degreeCentrality(gr,"road"));
        console.log(GraphAnalyticsLib.shortestPathToAllNodes(gr,"H","road","cost"));
        console.log(GraphAnalyticsLib.shortestPathToDestinationNode(gr,"H","S","road","cost"));
        console.log(GraphAnalyticsLib.closenessCentralityMeasure("H",gr,"road","cost"));
        console.log(GraphAnalyticsLib.inBetweenCentrality("H",gr,"road","cost"));
        console.log(GraphAnalyticsLib.eccentricityMeasure("H",gr,"road","cost"));

### Graph Creation in Node.js environment

    let graphanalyticslib = require("graphanalyticslib").graphanalyticslib

    let Node = graphanalyticslib.Node;
    let Relationship = graphanalyticslib.Relationship;
    let Graph = graphanalyticslib.Graph;
    let a = new Node("A");
    let b = new Node("B");
    let gr = new Graph("SchoolToHome");
    let r = new Relationship(1,"A","B","road",{"cost":5});
    gr.addNode(a);
    gr.addNode(b);
    gr.addRelationship(r);

## In Progress
* Increasing efficiency / optimization by parallel computing of algorithms
* Performing performance benchmarks
* Adding other algorithms
* Adding bulk loading of data
* Adding more statistical measures
