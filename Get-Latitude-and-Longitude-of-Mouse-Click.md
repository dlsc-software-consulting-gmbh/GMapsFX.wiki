```java
map.addUIEventHandler(UIEventType.click, (JSObject obj) -> {
    LatLong ll = new LatLong((JSObject) obj.getMember("latLng"));
    System.out.println("LatLong: lat: " + ll.getLatitude() + " lng: " + ll.getLongitude());
});
```