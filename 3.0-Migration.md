### Packaging
Packaging has been re-defined and the changes to the public API are as follows:

<table>
 <thead>
   <tr>
     <th>Class</th>
     <th>Previous</th>
     <th>Updated</th>
     <th>Notes</th>
   </tr>
 </thead>
 <tbody>
  <tr>
    <td><code>CDAArray</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td></td>
  </tr>
  <tr>
    <td><code>CDAAsset</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td></td>
  </tr>
  <tr>
    <td><code>CDAContentType</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td></td>
  </tr>
  <tr>
    <td><code>CDAEntry</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td></td>
  </tr>
  <tr>
    <td><code>CDAResource</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td></td>
  </tr>
  <tr>
    <td><code>CDASpace</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td></td>
  </tr>
  <tr>
    <td><code>CDASyncedSpace</code></td>
    <td>cda.model</td>
    <td>cda</td>
    <td>Renamed to <code>SynchronizedSpace</code></td>
  </tr>
  <tr>
    <td><code>CDALocale</code></td>
    <td>model</td>
    <td>cda</td>
    <td></td>
  </tr>
 </tbody>
</table>

### Fetching Resources

Replace any "module" calls with either `fetch()`/`observe()` calls and provide the type of resource you want to fetch:

#### 2.x
```java
// Blocking
client.assets().fetchAll();

// Asynchronous
client.assets().async().fetchAll(callback);

// RxJava
client.assets().rx().fetchAll(); // returns an Observable
```

#### 3.x
```java
// Blocking
client.fetch(CDAAsset.class).all();

// Asynchronous
client.fetch(CDAAsset.class).all(callback); // returns the provided callback

// RxJava
client.observe(CDAAsset.class).all(); // returns an Observable
```

Also make sure to go through the [change log](https://github.com/contentful/contentful.java/blob/master/CHANGELOG.md) for a detailed list of changes.