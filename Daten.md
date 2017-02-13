Neue Daten können eingepflegt werden, in dem die Datei [/daten/index.html](https://github.com/okfde/codingdavinci.de/blob/gh-pages/daten/index.html) editiert wird.

Um ein neues Datenset einzupflegen kann folgendes template verwendet werden. Die Datenseite wird mittels JavaScript anhand der unten angegeben Struktur gerendert.

##Elemente 

### data-entry
```
<div class="data-entry" id="datasetname"></div>
```
Container fur einen neuen Datensatz. Er enthält 2 Subcontainer: **data-interlude** für die Angaben zur Institution und **data-point** für die einzelnen veröffentlichten Datensätze. Es kann also mehrere "data-point" Sektionen geben.

### data-interlude
```
<div class="data-interlude">
   <h3>Name der Institution</h3>
</div>
``` 
Der "data-interlude" container enthält lediglich eine Überschrift der 3. Ebene. Dieser dient zur Überschrift des Datensatzes

### data-point
Enthält alle Beschreibungen des Datensatzes inklusive Bild, Beschreibung und Dateityp.
```
<div class="data-point">
   <div class="data-media">
      <div class="thumbnail">
	<img src="|Pfad zum Bild|" alt="Bildbeschreibung"/>
      </div>
   </div>
   <div class="data-content">
      <h4>Kurzbeschreibung</h4>
      <p>Ausführliche Beschreibung</p>
   </div>
   <div class="data-meta">
      <dl>
         <dt>Namensnennung</dt>
         <dd>Name der Institution</dd>

	 <dt>Lizenz</dt>
	 <dd class="data-license">
	   <span class="label label-danger">Lizenz</span>
	 </dd>
	 <dt>Dateityp</dt>
	 <dd class="data-type">
	    <span class="label label-info">Dateityp1</span>
	    <span class="label label-info">Dateityp2</span>
	 </dd>
	 <dt>Jahr</dt>
	    <dd class="data-year">
	       <span class="label label-warning">Jahr der Veröffentlichung</span>
	    </dd>
	 <dt>Links</dt>
	    <dd>
	       <a href="#">Metadaten</a><br/>
	       <a href="#">Fotos</a><br/>
	    </dd>
	 </dl>
    </div>
</div>
```

## Beispiel: Nachlass Karl Lutz - Stadtarchiv Speyer

```
<div class="data-entry" id="stadtarchiv-speyer">
	<div class="data-interlude">
		<h3>Abteilung Kulturelles Erbe  - Stadtarchiv Speyer</h3>
	</div>
	<div class="data-point">
		<div class="data-media">
			<div class="thumbnail">
				<img src="{{ site.baseurl }}img/daten/stadtarchivspeyer_nachlasskarllutz.jpg" alt="Stadtarchiv Speyer Nachlass Karl Lutz"/>
			</div>
		/div>
		<div class="data-content">
			<h4>Fotografien aus dem Ersten und vor allem Zweiten Weltkrieg, hauptsächlich von der Ostfront und Italien. Alltag und Kriegsgeschehen werden gleichermaßen abgebildet.</h4>
			<p>
				Der Fotonachlass von Karl Lutz umfasst ca. 5.000 Fotografien auf unterschiedlichem Trägermaterial. Die enthaltenen Negative, Dias, Glasplatten und Abzüge sind weitestgehend digitalisiert. Dabei wurden auch Rückseitenvermerke und Notizen aufgenommen. Die Fotosammlung bietet Motive unterschiedlichster Art. Neben zahlreichen Aufnahmen, die den Alltag der Menschen in den Kriegsgebieten darstellen und typischen Motiven aus dieser Zeit, wie Panzer und Schützengräben, findet man Porträt­, Gruppen­ und Landschaftsaufnahmen. Bemerkenswert an diesem Bestand ist die Sichtweise eines Fotografen, der von Beruf Archivar ist. So hatte Karl Lutz kein Interesse daran, Bilder zu Propagandazwecken aufzunehmen, sondern fotografierte aus der Sicht des aufmerksamen Beobachters. Davon zeugen auch spezielle Bildmotive, wie zum Beispiel eine Serie von Straßen­ und Hinweisschildern. Auch die professionelle Beschriftung der Bilder ist eher ungewöhnlich. Die Bilder sind datiert, weitere Informationen konnten teilweise durch Vermerke und Recherchen der Bearbeiter erschlossen werden. Der gesamte Bestand samt Metadaten wird für Coding Da Vinci zur Verfügung gestellt. Lediglich einige private Familienfotografien wurden herausgenommen.
			</p>
		</div>
		<div class="data-meta">
			<dl>
				<dt>Namensnennung</dt>
				<dd>Stadtarchiv Speyer</dd>

				<dt>Lizenz</dt>
				<dd class="data-license">
					<span class="label label-danger">CC-BY-SA</span>
				</dd>
				<dt>Dateityp</dt>
				<dd class="data-type">
					<span class="label label-info">XML</span>
					<span class="label label-info">JPEG</span>
				</dd>
				<dt>Jahr</dt>
				<dd class="data-year">
					<span class="label label-warning">2015</span>
				</dd>
				<dt>Links</dt>
				<dd>
					<a href="https://offenedaten.de/dataset/nachlass-lutz/resource/e6cbaece-343b-4dc1-be4d-c982e8969273">Metadaten</a><br/>
					<a href="https://www.flickr.com/photos/132154516@N03/">Fotos</a><br/>
					<a href="{{ site.baseurl }}downloads/datenpraesentation-2015/stadtarchiv-speyer.pdf">Datenpräsentation</a>
				</dd>
			</dl>
		</div>
	</div>
</div>
```