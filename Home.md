Welcome to the TrackU-System wiki!

LBSs are becoming extremely popular recently. However, as the inevitable location privacy releasing conflicts with the
increasing privacy concerns, most of users believe that the positioning technologies such as GPS and Cell ID localization
techniques for mobile devices should be used with extreme caution. Actually, they often ignore the well-used wireless
localization technique, which is often well-hidden owning to the pretty little overhead and WiFi accessing permission is popular to users in mobile social networks. Since the accuracy of WiFi-based localization technique provided by free location services on Android platform like Google is relatively lower (about 80 m), most of users ignore location privacy leakage caused by WiFi accessing permission. Unfortunately, many solutions can improve the accuracy of WiFi-based localization technique, identify users and gain their private information. These attacks could potentially turn the originally harmless information coming from SDKs into serious privacy breaches. 

Although this problem has caused the system designers' attention in Android 6.0[new change in Android6.0](http://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-hardware-id)(API level 23). But in order to ensure the compatibility for low version of the applications, the problem is still there. If the malicious attackers use low level SDK (less than API 23), they can still obtain the complete WiFi list without any location-related permission. 

Thus we propose TrackU, an automated user location tracking and mobility behavior analyzing scheme. Based on the well-applied permission of accessing WiFi state, TrackU could track users’ locations exactly, analyze their mobility behavior, and estimate other sensitive information, such as homes, workplaces, habits and customs. Our work is expected to serve as a call for the public to pay more attentions to potential risks brought by WiFi accessing permission and then urge service providers to improve location privacy-preserving techniques.

