# ONLINE RESOURCES

## BLOG POSTS
###  EXISTING SOLUTIONS

1. **"Open source collaborative text editors"**

- **AUTHOR**: Jure Triglav 
- **DATE**: May 2019
- **LINK**: https://juretriglav.si/open-source-collaborative-text-editors/
- **SUMMARY**: A quest for the best open-source rich text editor, a "plug-and-play editor usable in a product". Two products answer this problem: CKEditor5 and Atlaskit Editor.
- **CONCLUSION**: It exists two good products to plug and play in order to build a product based on collaborative edition.

2. **"Open Source Collaborative Editors"**
- **AUTHOR**: Pierre Hedkvist
- **DATE**: Feb 2019
- **LINK**: https://www.pierrehedkvist.com/posts/4-open-source-collaborative-editors
- **SUMMARY**: A test of different solutions that exist in the field. 
    - **Firepad** that saves any backend necessity since you just have to past it. Three different front-end editors: CodeMirror, Monaco, and Ace.js.
    - **ShareDB**: real-time sync for JSON based docs; use OT algorithm; use Quill as front-end editor; good for embedding images (base64?)
    - **Yjs**: CRDT; offline-first P2P; supports Ace, CodeMirror, Monaco; communication protocols: WebRTC, WebSockets, and XMPP.
    - **CKEditor5**: great interface; GPL2+ license. 
- **CONCLUSION**: A simple plug&play solution, Firepad, exists and is the best for those who don't want to put hands in the backend.

### FEEDBACK AFTER IMPLEMENTATION
1. **"Lessons learned from creating a rich-text editor with real-time collaboration"**
- **AUTHOR**: Szymon Cofalik
- **DATE**: Oct 2018
- **LINK**: [https://ckeditor.com/blog/Lessons-learned-from-creating-a-rich-text-editor-with-real-time-collaboration/](https://ckeditor.com/blog/Lessons-learned-from-creating-a-rich-text-editor-with-real-time-collaboration/)
- **SUMMARY**: 
    - changing the approach and **making collaborative a core feature**, so rewriting entirely the product they have (CKEditor4)
    - **4 years** to succeed
    - "Real real-time collaboration" : not really supported by products that boast to support it.
    - Some **shortcuits and pitfalls**: content locking; "read-only" mode; manula conflict resolution; poor conflict resolution; basic features.
    - **Core problem**: resolve ***conflicts*** to ensure ***consistency***. Not possible to act as if conflicts will be unfrequent and so skip them!
    - **Approaches to resolve conflicts**: **OT** and **CRDT**. They chose OT.
    - But **basic OT** (insert, delete, change attributes) is not enough for a powerful WYSIWYG HTML editor and not a plain text editor: linear data model does not fit the tree-based HTML language.
    - **Development of an OT for tree data structure** -> 1 year at least and modifications during 2 years.
    - **Enhancement over the basic three operations** : rename; split, merge, wrap, unwrap; marker. Goal: get some good semantics( split vs insert+move)
    - **Further Extensions**:  graveyard root; ranges of nodes; operation breaking; selective undo mechanisms.
    - **Dedicated collabortion features**: comment features; User's selection; presence list 
- **CONCLUSION** : 
    - They built a product with a ton of features, not just text and images with no tradeoffs regarding the user experience.
    - Very long effort (42 man-years) with many developpers to succeed (25+)
    - Build from scratch OT.
    - Very powerful solution
    - Our project does not have to cover all the features of an editor since editing is not the core problem; core problem is writing in a collabortive way. CKEditor could be considered as a too powerful solution. We can assume tradeoffs in the user experience with editing features. 

## WYSIWYG EDITORS

* List: https://github.com/JefMari/awesome-wysiwyg

## CORE KNOWLEDGE
(Order does not matter)
### OT: operational transformations
1. **Understanding and Applying Operational Transformation**
- **AUTHOR**: Daniel Spiewak
- **DATE**: May 2010
- **LINK**: [http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation](http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation)
- **SUMMARY**:
    - operation : action on a document
    - operation is a sequence of components which performs a singular action 
 2. **Generalizing Operational Transformation to the Standard General Markup Language**
 - **AUTHORS**: Aguido Horatio Davis, Chengzheng Sun, Junwei Lu
- **DATE**: ???
- **LINK**: [http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation](http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation)
- **SUMMARY**:
    - Academic paper GKEditor team worked on during the OT algorithm construction phase.
    - Extends OT to support XML, HTML
 3.
 ### CRDT: Convergent Replicated Data Types
 1. **Efficient State-based CRDTs by Delta-Mutation**
- **AUTHORS**: Paulo Sergio Almeida, Ali Shoker, Carlos Baquero
- **DATE**: May 2014
- **LINK**:  [http://gsd.di.uminho.pt/members/cbm/ps/delta-crdt-draft16may2014.pdf](http://gsd.di.uminho.pt/members/cbm/ps/delta-crdt-draft16may2014.pdf)
- **SUMMARY**:
2. **Strong Eventual Consistency and Conflict-free Replicated Data Types**
- **AUTHOR**: Marc Shapiro
- **DATE**: Aug 2011
- **LINK**:  [https://www.microsoft.com/en-us/research/video/strong-eventual-consistency-and-conflict-free-replicated-data-types/](https://www.microsoft.com/en-us/research/video/strong-eventual-consistency-and-conflict-free-replicated-data-types/)
- **SUMMARY**:
    - Good introduction to CRDT 
3. **A comprehensive study of Convergent and Commutative Replicated Data Types**
- **AUTHORS**: Marc Shapiro, Nuno Preguiça, Carlos Baquero, Marek Zawirski
- **DATE**: Jan 2011
- **LINK**:  [https://hal.inria.fr/file/index/docid/555588/filename/techreport.pdf](https://hal.inria.fr/file/index/docid/555588/filename/techreport.pdf)
- **SUMMARY**:
4. **Readings in conflict-free replicated data types**
- **AUTHOR**: Christopher Meiklejohn
- **DATE**: Jul 2014
- **LINK**:  [https://christophermeiklejohn.com/crdt/2014/07/22/readings-in-crdts.html](https://christophermeiklejohn.com/crdt/2014/07/22/readings-in-crdts.html)
- **SUMMARY**:
    - A comprehensive list of link to article around CRDT researches and applications.
5. **CRDT: Datatypes for the Apocalypse**
- **AUTHOR**: Alexander Songe
- **DATE**: 2015
 **LINK**: [http://confreaks.tv/videos/elixirconf2015-crdt-datatype-for-the-apocalypse](http://confreaks.tv/videos/elixirconf2015-crdt-datatype-for-the-apocalypse)
- **SUMMARY**:
    - Elixir
 6. **Delta State Replicated Data Types**
 - **AUTHORS**: Paulo Sergio Almeida, Ali Shoker, and Carlos Baquero
- **DATE**: 2016
- **LINK**: [https://arxiv.org/pdf/1603.01529.pdf](https://arxiv.org/pdf/1603.01529.pdf)
- **SUMMARY**:
7. **Practical data synchronization with CRDTs**
 - **AUTHOR**: Dmitry Ivanov
- **DATE**: Mar 2016
- **LINK**:  https://youtu.be/veeWamWy8dk?t=285
- **SUMMARY**:
    - **DT**: Data Types that have their own algebra
    - **Replicated** : data that are meant to be distributed
    - No **Conflicts**
    - How? **Merge** algo on every nodes. Must be a pure functions: same inputs same outputs, on every replicas.
    - Merge is an operation on binary CDRT's -> commutative, associative, idempotent
    - Commutative: XY = YX
    - Associative: (X*Y)*Z= X*(Y*Z)
    - Idempotent: XX=X
    - **Commutativity and associativity** resolve the problem with **order** in distributed systems.
    - **Idempotency** fights events delivered **more than once**.
    - Data communication flow decoupled from the data manipulation flow.
    - **Examples**: G-Counter, G-Set, and sets that fits an application NavCloud.
    - **Considerations & Limitations** : 
        - Garbage collection? tombstones -> growth
        - All nodes need to have seen the element to delete before deletion.
        - Delta (diff) of the state over the whole state to reduce bandwith => optimized with "scoped diff"; server responds with value that won over the value send by the client. 
        - clock metadata to evaluate what to send between two susbcriptions to observe the modifications of the state.
        - problem with time: no reliable time. 
        - Time is causality-> so the clock metadata just have to ensure that the time always increase.
- **CONCLUSION**: 
    - They reduce CRDT to a computation over a collection (set) specifically defined to solve their practical problem.
 8. **CRDTs and the Quest for Distributed Consistency**
 - **AUTHOR**: Martin Kleppmann
 - **DATE** : Oct 2018
 - **LINK**: https://www.youtube.com/watch?v=B5NULPSiOGw&t=2115s

### DISTRIBUTED SYSTEMS
1.**Time, Clocks, and the Ordering of Events in a Distributed System**
- **AUTHOR**: Leslie Lamport
- **DATE**: Oct 1977
- **LINK**:  [https://amturing.acm.org/p558-lamport.pdf](https://amturing.acm.org/p558-lamport.pdf)
- **SUMMARY**:

###TO EXPLORE
1.**Presence in Phoenix**
- **AUTHOR**: Chris McCord
- **DATE**: 2016
- **LINK**: https://youtu.be/9dALrnCOLNE
- **SUMMARY**:
    - On the Presence feature in Phoenix.
 2. **LASP**
 - **LINK**: [https://github.com/lasp-lang/lasp](https://github.com/lasp-lang/lasp)
 -  **EXAMPLES**: [http://marianoguerra.org/posts/playing-with-lasp-and-crdts.html](http://marianoguerra.org/posts/playing-with-lasp-and-crdts.html)
 - **SUMMARY**:   
"Lasp is a programming model for synchronization-free computations.
The goal of Lasp is to allow you to write a program once and know that it will behave the same whether it is executed on one computer or distributed across many."
