## LongRunningTaskNewsstandExample

A minimized project that demonstrates how use Apple Push Notifications as remote notifications for newsstand-content to implement long running tasks.  The project has two major pieces:
- a python webserver program run on a host accessible to your iOS device
- an xcode project that will be deployed and run on your iOS device

The project was derived and updated from a tutorial by Viggiosoft that can be found [here](http://www.viggiosoft.com/blog/blog/2011/10/17/ios-newsstand-tutorial/).

### Configuring python webserver program

The webserver program `notify.py` needs a great deal of customization to work:
- a `...Cert.pem` file must be created and in same directory as `notify.py` and code in `notify.py` must be updated with the name of this file.
- a `...Key.pem` file must be created and in same directory as `notify.py` and code in `notify.py` must be updated with the name of this file.
- a token given to the iOS app at runtime and displayed in the console log output must be added to `notify.py` (see **Running the iOS app** below)
- installation of the python Apple Push Notification service framework by David Jacobs

The creation of the `.pem` files is non-trivial:
- create a certificate signing request using OSX's Keychain Access tool                                                            
- create a new app via the iOS Developer Center                                                                                    
- create a development SSL certificate for app via the iOS Developer Center                                                        
- download the development SSL certificate to your OSX machine                                                                     
- create an SSL certificate `.pem` file via openssl and the SSL certificate you download on your OSX machine (this is the `...Cert.pem` file)
- create a private key `.pem` file via the certificate signing request, and .pem SSL certificate (this is the `...Key.pem` file)
an excellent tutorial on how to set up the `.pem` files can be found [here](http://www.raywenderlich.com/32960/apple-push-notification-services-in-ios-6-tutorial-part-1).

In addition you must install David Jacob's python framework for the Apple Push Notification Service located [here](https://github.com/djacobs/PyAPNs.git).  `notify.py` uses this framework.  To keep things easy, I just copied `notify.py` to the root directory of the `PyAPNs` framework.

### Running the python webserver program

NOTE: You will need to run the iOS app first to configure `notify.py` with the id of the token that links the iOS app to Apple's push notificaions (see **Running the iOS app** below).

Once the `notify.py` file has been configured correctly a run of the program looks like this:

    bowsprit:PyAPNS bdugan$ python notify.py
    Creating APNS
    Registering response listener
    Sending notification
    Enter PEM pass phrase:
    Waiting for program to end (takes about a minute to timeout)

As a result of running the program a notification will be sent to the iOS app `edu.stonehill.Newsstand` running on your iOS device.  Outside of the app, you can use the iOS Notification center to view and manage the remote notifications.

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskNewsstandExample/Screenshot.png" height=500/>

### Running the iOS app

The xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback) or standalone after deployed to an iOS device. After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskNewsstandExample/ScreenshotII.png" height=500/>

- `Magazine Issue X`: an issue of the magazine that can be downloaded from the issue server.  The issue has a status of:
  - `TAP TO DOWNLOAD` - the issue has not been downloaded to the iOS device, tapping the issue will start the download
  - `TAP TO READ` - the issue has been downloaded to the iOS device, tapping the issue will render it for reading
- `GarbageCan Icon` - removes all issues from the iOS device
- `Refresh Icon` - re-queries the issue server for a list of all issues available for the magazine

In addition the following output will appear in the console:

    2015-12-04 13:44:21.535 Newsstand[1055:39602] -[AppDelegate application:didFinishLaunchingWithOptions:]: [Inactive]:Infinite, LAUNCH OPTIONS = (null)
    2015-12-04 13:44:21.717 Newsstand[1055:39602] -[AppDelegate applicationDidBecomeActive:]: [Active]:Infinite
    2015-12-04 13:44:21.725 Newsstand[1055:39602] -[AppDelegate application:didRegisterForRemoteNotificationsWithDeviceToken:]: [Active]:Infinite, registered with device token: 85488af12fe8c717d4fb5c83a7cd6fd341fde4a1832cdff4073ccde1628023d1
    2015-12-04 13:44:22.234 Newsstand[1055:39703] __26-[Publisher getIssuesList]_block_invoke: list of issues: (
            {
            Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-0.pdf";
            Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-0.png";
            Date = "2011-10-01 06:00:00 +0000";
            Name = "Magazine-0";
            Title = "Magazine Issue 0";
            },
            {
            Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-1.pdf";
            Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-1.png";
            Date = "2011-10-15 06:00:00 +0000";
            Name = "Magazine-1";
            Title = "Magazine Issue 1";
            },
           {
           Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-2.pdf";
           Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-2.png";
           Date = "2011-11-01 07:00:00 +0000";
           Name = "Magazine-2";
           Title = "Magazine Issue 2";
           },
          {
          Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-3.pdf";
          Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-3.png";
          Date = "2011-11-15 07:00:00 +0000";
          Name = "Magazine-3";
          Title = "Magazine Issue 3";
          },
         {
         Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-4.pdf";
         Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-4.png";
         Date = "2011-12-01 07:00:00 +0000";
         Name = "Magazine-4";
         Title = "Magazine Issue 4";
         }
    )

At this point none of the issues of the magazine have been downloaded to the iOS device.  Tap on `Magazine Issue 2` to download a large issue.  While the application is in the foreground, a progress bar will track the progress of the download.  When the download is complete, the status of the issue will change to `TAP TO READ`.  The download as a **foreground** task invokes the following methods:
- `NSURLConnectionDownloadDelegate -> connection:didWriteData:totalBytesWritten:expectedTotalBytes:`
- `NSURLConnectionDownloadDelegate -> connectionDidFinishDownloading:destinationURL:`

as evidenced by this console output:

    2015-12-04 14:00:30.909 Newsstand[1055:39602] NOTE: REMINDSMA not using NSSearchPathForDirectoriesInDomains
    2015-12-04 14:00:34.084 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [220096] bytes of [6615413] or 0.033 percent
    2015-12-04 14:00:34.713 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [560376] bytes of [6615413] or 0.085 percent
    2015-12-04 14:00:35.301 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [1049800] bytes of [6615413] or 0.159 percent
    2015-12-04 14:00:35.971 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [1613072] bytes of [6615413] or 0.244 percent
    2015-12-04 14:00:36.516 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [2280600] bytes of [6615413] or 0.345 percent
    2015-12-04 14:00:37.152 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [3237728] bytes of [6615413] or 0.489 percent
    2015-12-04 14:00:37.756 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [4452600] bytes of [6615413] or 0.673 percent
    2015-12-04 14:00:38.341 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Active]:Infinite,  downloaded [5983136] bytes of [6615413] or 0.904 percent
    2015-12-04 14:00:38.869 Newsstand[1055:39602] -[StoreViewController connectionDidFinishDownloading:destinationURL:]: [Active]:Infinite, download complete... file is being copied to /var/mobile/Containers/Data/Application/CCD974ED-F53D-420D-BA19-F885ED0466DE/Library/Caches/Newsstand/5EE7646A-0BBF-465D-903D-8AE5B7ACAC48/magazine.pdf

Now follow these steps to put the iOS application in the background AND send it a remote notification via Apple's Push Notification Service:
- copy and paste the token displayed to the variable `token_hex` in the webserver program `notify.py`
- make sure that the `...Cert.pem` and `...Key.pem` files have been properly configured and placed in the same directory as `notify.py`
- place the iOS app in the background (e.g. via the home button on the iOS device)
- run `notify.py`

You will see the following iOS app console output (the `notify.py` console output was described earlier):

    2015-12-04 14:08:31.296 Newsstand[1055:39602] -[AppDelegate applicationWillResignActive:]: [Active]:Infinite
    2015-12-04 14:08:31.897 Newsstand[1055:39602] -[AppDelegate applicationDidEnterBackground:]: [Background]:Infinite
    2015-12-04 14:08:39.729 Newsstand[1055:39602] -[AppDelegate application:didReceiveRemoteNotification:fetchCompletionHandler:]: [Background]:29.972828(s), {
        aps =     {
            alert = "Watson, come here I need you.";
            badge = 1;
            "content-available" = 1;
        };
    }
    2015-12-04 14:08:39.731 Newsstand[1055:39602] -[AppDelegate doBackgroundDownload]: [Background]:29.970831(s)
    2015-12-04 14:08:41.421 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Background]:38.275029(s),  downloaded [350416] bytes of [6615413] or 0.053 percent
    2015-12-04 14:08:47.016 Newsstand[1055:39602] -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Background]:14.811118(s),  downloaded [6358168] bytes of [6615413] or 0.961 percent
    2015-12-04 14:08:47.041 Newsstand[1055:39602] -[StoreViewController connectionDidFinishDownloading:destinationURL:]: [Background]:179.785491(s), download complete... file is being copied to /var/mobile/Containers/Data/Application/CCD974ED-F53D-420D-BA19-F885ED0466DE/Library/Caches/Newsstand/34BEF518-8B72-4CE3-89DE-66AE7F89EB57/magazine.pdf

Results of experimentation show that an when an iOS app is in the background and processes a remote push notification:
- ** 30 seconds ** for `UIApplicationDelegate -> application:didReceiveRemoteNotification:fetchCompletionHandler:`
- ** 40 seconds ** shared repeated calls to `NSURLConnectionDownloadDelegate ->onnection:didWriteData:totalBytesWritten:expectedTotalBytes:` up to but not including the last call
- ** 15 seconds ** for last last call to  `NSURLConnectionDownloadDelegate ->onnection:didWriteData:totalBytesWritten:expectedTotalBytes:`
- **180 seconds ** for call to `NSURLConnectionDownloadDelegate -> connectionDidFinishDownloading:destinationURL`

Results of experimentation when the application is launched by a remote push notification different results:
- ** Infinite ** in total for call to `UIApplicationDelegate -> application:didFinishLaunchingWithOptions:`
- ** Infinite ** in total for call to `UIApplicationDelegate -> application:didReceiveRemoteNotification:fetchCompletionHandler:`
- ** 40 seconds ** shared repeated calls to `NSURLConnectionDownloadDelegate ->onnection:didWriteData:totalBytesWritten:expectedTotalBytes:` up to but not including the last call
- ** 15 seconds ** for last last call to  `NSURLConnectionDownloadDelegate ->onnection:didWriteData:totalBytesWritten:expectedTotalBytes:`
- **180 seconds ** for call to `NSURLConnectionDownloadDelegate -> connectionDidFinishDownloading:destinationURL`

as evidenced by the following console output:

    Dec 4 15:53:38 Crealock Newsstand[1292] <Warning>: -[AppDelegate application:didFinishLaunchingWithOptions:]: [Background]:Infinite, LAUNCH OPTIONS = {
	    UIApplicationLaunchOptionsRemoteNotificationKey =     {
	        aps =         {
	            alert = "Watson, come here I need you.";
	            badge = 1;
	            "content-available" = 1;
	        };
	    };
	}
    Dec  4 15:53:38 Crealock Newsstand[1292] <Warning>: -[AppDelegate application:didReceiveRemoteNotification:fetchCompletionHandler:]: [Background]:Infinite, {
	    aps =     {
	        alert = "Watson, come here I need you.";
	        badge = 1;
	        "content-available" = 1;
	    };
	}
    Dec  4 15:53:38 Crealock Newsstand[1292] <Warning>: -[AppDelegate doBackgroundDownload]: [Background]:Infinite
    Dec  4 15:53:38 Crealock Newsstand[1292] <Warning>: NOTE: REMINDSMA not using NSSearchPathForDirectoriesInDomains
    Dec  4 15:53:38 Crealock Newsstand[1292] <Warning>: __26-[Publisher getIssuesList]_block_invoke: list of issues: (
	        {
	        Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-0.pdf";
	        Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-0.png";
	        Date = "2011-10-01 06:00:00 +0000";
	        Name = "Magazine-0";
	        Title = "Magazine Issue 0";
	    },
	        {
	        Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-1.pdf";
	        Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-1.png";
	        Date = "2011-10-15 06:00:00 +0000";
	        Name = "Magazine-1";
	        Title = "Magazine Issue 1";
	    },
	        {
	        Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-2.pdf";
	        Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-2.png";
	        Date = "2011-11-01 07:00:00 +0000";
	        Name = "Magazine-2";
	        Title = "Magazine Issue 2";
	    },
	        {
	        Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-3.pdf";
	        Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-3.png";
	        Date = "2011-11-15 07:00:00 +0000";
	        Name = "Magazine-3";
	        Title = "Magazine Issue 3";
	    },
	        {
	        Content = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-4.pdf";
	        Cover = "http://www.viggiosoft.com/media/data/blog/newsstand/magazine-4.png";
	        Date = "2011-12-01 07:00:00 +0000";
	        Name = "Magazine-4";
	        Title = "Magazine Issue 4";
	    }
	)
    Dec  4 15:53:38 Crealock nsurlsessiond[119] <Warning>: tcp_connection_set_timeframe Using minimum duration of 1 minute.
    Dec  4 15:53:39 Crealock Newsstand[1292] <Warning>: -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Background]:38.797776(s),  downloaded [1569632] bytes of [20425452] or 0.077 percent
    Dec  4 15:53:39 Crealock Newsstand[1292] <Warning>: -[AppDelegate application:didRegisterForRemoteNotificationsWithDeviceToken:]: [Background]:38.762768(s), registered with device token: 85488af12fe8c717d4fb5c83a7cd6fd341fde4a1832cdff4073ccde1628023d1
    Dec  4 15:53:39 Crealock Newsstand[1292] <Warning>: -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Background]:38.406192(s),  downloaded [3136592] bytes of [20425452] or 0.154 percent
    Dec  4 15:53:46 Crealock Newsstand[1292] <Warning>: -[StoreViewController connection:didWriteData:totalBytesWritten:expectedTotalBytes:]: [Background]:14.802313(s),  downloaded [20425452] bytes of [20425452] or 1.000 percent
    Dec  4 15:53:46 Crealock Newsstand[1292] <Warning>: -[StoreViewController connectionDidFinishDownloading:destinationURL:]: [Background]:179.786269(s), download complete... file is being copied to /var/mobile/Containers/Data/Application/6FDE9755-91DF-4351-B591-E0934D92BBFA/Library/Caches/Newsstand/66CF31CD-0E1F-467B-AAE9-EF7EA82A498C/magazine.pdf
    Dec  4 15:53:46 Crealock Newsstand[1292] <Warning>: -[StoreViewController connectionDidFinishDownloading:destinationURL:]: Error copying file from file:///private/var/mobile/Containers/Data/Application/6FDE9755-91DF-4351-B591-E0934D92BBFA/Library/Caches/bgdl-1292-c94d250c054bd6eb.pdf to /var/mobile/Containers/Data/Application/6FDE9755-91DF-4351-B591-E0934D92BBFA/Library/Caches/Newsstand/66CF31CD-0E1F-467B-AAE9-EF7EA82A498C/magazine.pdf
