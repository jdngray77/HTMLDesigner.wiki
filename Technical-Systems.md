
# Events 
The IDE uses a single global subscription model for event listeners, called the [Event Notifier](https://github.com/jdngray77/HTMLDesigner/blob/beta/src/com/jdngray77/htmldesigner/backend/EventNotifier.kt).

This Event Notifier makes it really easy for any object, anywhere in the IDE, to *subscribe* to an event.

It's similar to the event listener systems that you'll have used in Java frameworks before, differing only slightly.

> *The full list of events can be found [here](https://github.com/jdngray77/HTMLDesigner/blob/beta/src/com/jdngray77/htmldesigner/backend/EventNotifier.kt#L26).*

## Subscribing to an event
 1. Implement the [Subscriber](https://github.com/jdngray77/HTMLDesigner/blob/4c4209e5e80f248178f6aef635f4ec6c6bfc8c14/src/com/jdngray77/htmldesigner/backend/EventNotifier.kt#L53) interface.

``` Kotlin
interface Subscriber
   fun notify(e: EventType)
```

 2. In your constructor, subscribe to the events you'd like to listen to. Note that you can listen to as many events as you wish.

``` Kotlin
/**
* My Class.
* 
* Updates when a new HTML Document is created or deleted.
*/
class myClass : Subscriber {

   init {
       EventNotifier.subscribe(this, EventType.PROJECT_PAGE_DELETED, EventType.PROJECT_PAGE_CREATED)
   }

...

}
```

3. Use the method provided by the interface to receive the notifications the object is subscribed to.
``` Kotlin
    override fun notify(e: EventType) {
       ...
    }

```

Optionally, if subscribed to multiple events, you can use the parameter to perform different actions.


``` Kotlin
    override fun notify(e: EventType) {
        when (e) {
             EventType.USER_SAVE -> ...
             EventType.USER_EXIT -> ...
        }
    }

```

## Notifying an event

Notifications can easily be propagated with `EventNotifier#notifyEvent`

```Kotlin
EventNotifer.notifyEvent(EventType.XXX)
```

or, if writing in Kotlin, use the enum extension method for less boilerplate (as of [`871f70e`](https://github.com/jdngray77/HTMLDesigner/commit/871f70e46c4c8d9c29c2db728dc3bb3a2c1da309))

```Kotlin
EventType.XXX.notify()
```


# The Editor Model 

The IDE opens HTML documents into a [`DocumentEditor`](https://github.com/jdngray77/HTMLDesigner/blob/beta/src/com/jdngray77/htmldesigner/frontend/DocumentEditor.kt), which is displayed within a tab in the centre of the IDE

A `DocumentEditor` is a wrapper containing : 
 - a document which may be edited
 - a `WebView` to render it 
 - And a small handful of logistical parts to help with the editing (Such as a reference to the selected tag, document saving, and a dirty flag to prevent losing changes when quitting.).  

The document editor does not, however, manipulate the document. Document read and writes are achieved through the [`MVC`](https://github.com/jdngray77/HTMLDesigner/blob/beta/src/com/jdngray77/htmldesigner/MVC.kt), and notifications of document change / edits are archived through the EventNotification service.

The IDE surrounding the `DocumentEditor` is automatically updated using the Event system when documents are edited or switched between, so it always represents and modifies the currently selected `DocumentEditor`.




