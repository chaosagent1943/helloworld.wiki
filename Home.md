Welcome to the helloworld wiki!
Beginner's note:
20171016
Android Programming_Chapter 12_Dialogs


Fragment is a fragment of activity. The FragmentView (which is prepared by Fragment.onCreateView) is a fragment of ActivityView. Fragment is valuable because it offer extra flexibility on composing and decomposing views.
The setup of a Fragment:
Fragment.java: override onCreate(), onCreateView(), and other necessary methods
In onCreate(), prepare all the instantiations needed.
onCreateView(), inflate the fragment view, including all the buttons and their listeners, at last, return the view.

layout_fragment.xml: this is the view setup for your Fragment.

FragmentManager(v4 or native Fragment) in Activity: The Fragment.java cannot show its fragment view except through Activity.java. In Activity, a FragmentManager(in onCreate()) is required to handle all the Fragments this Activity is associated with.


The vehicle which is capable of transfer msg:
Bundle (putArguments(), getArguments())

TAGS is required to guarantee the accuracy in communications among activities or fragments. It is a handshake model, which means you find the right guy to talk with and deliver the right msg.

