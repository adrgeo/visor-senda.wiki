Welcome to the visor-senda wiki!


<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="initial-scale=1,user-scalable=no,maximum-scale=1,width=device-width">
        <meta name="mobile-web-app-capable" content="yes">
        <meta name="apple-mobile-web-app-capable" content="yes">
        <link rel="stylesheet" href="css/leaflet.css" />
        <link rel="stylesheet" type="text/css" href="css/qgis2web.css">
        <link rel="stylesheet" href="css/label.css" />
        <link rel="stylesheet" href="css/MarkerCluster.css" />
        <link rel="stylesheet" href="css/MarkerCluster.Default.css" />
        <link rel="stylesheet" href="css/leaflet.draw.css" />
        <link rel="stylesheet" href="css/leaflet.measurecontrol.css" />
        <script src="js/leaflet.js"></script>
        <script src="js/OSMBuildings-Leaflet.js"></script>
        <script src="js/leaflet-hash.js"></script>
        <script src="js/label.js"></script>
        <script src="js/Autolinker.min.js"></script>
        <script src="js/leaflet.draw.js"></script>
        <script src="js/leaflet.measurecontrol.js"></script>
        <script src="js/leaflet.markercluster.js"></script>
        <style>
        html, body, #map {
            width: 100%;
            height: 100%;
            padding: 0;
            margin: 0;
        }
        </style>
        <title></title>
    </head>
    <body>
        <div id="map">
        </div>
        <script src="data/json_ZonasUrbanas2.js"></script>
        <script src="data/json_TramosSenda3.js"></script>
        <script src="data/json_TramosCompartidosConVehculos4.js"></script>
        <script src="data/json_LugaresdeInteres5.js"></script>
        <script src="data/json_Cruces6.js"></script>
        <script>
        L.ImageOverlay.include({
            getBounds: function () {
                return this._bounds;
            }
        });
        var map = L.map('map', {
            measureControl:true,
            zoomControl:true, maxZoom:28, minZoom:1
        })
        var hash = new L.Hash(map);
        map.attributionControl.addAttribution('<a href="https://www.aytoteverga.org" target="_blank">Ayuntamiento de Teverga </a>'); 
		map.attributionControl.addAttribution('<a href="https://mapicons.mapsmarker.com/" target="_blank">Iconos "Maps Icons collection" </a>');
        var feature_group = new L.featureGroup([]);
        var bounds_group = new L.featureGroup([]);
        var raster_group = new L.LayerGroup([]);
        var basemap0 = L.tileLayer('http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '&copy; <a href="http://openstreetmap.org">OpenStreetMap</a> contributors,<a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>',
            maxZoom: 28
        });
        basemap0.addTo(map);
        var initialOrder = new Array();
        var layerOrder = new Array();
        function stackLayers() {
            for (index = 0; index < initialOrder.length; index++) {
                map.removeLayer(initialOrder[index]);
                map.addLayer(initialOrder[index]);
            }
            if (bounds_group.getLayers().length) {
                map.fitBounds(bounds_group.getBounds());
            }
        }
        function restackLayers() {
            for (index = 0; index < layerOrder.length; index++) {
                layerOrder[index].bringToFront();
            }
        }
        layerControl = L.control.layers({},{},{collapsed:false});
        var overlay_VerMapa0 = L.tileLayer.wms('http://www.ign.es/wms-inspire/mapa-raster', {
            layers: 'mtn_rasterizado',
            format: 'image/jpeg',
            transparent: true,
            continuousWorld : true,
        });
        var overlay_Ortofoto1 = L.tileLayer.wms('http://www.ign.es/wms-inspire/pnoa-ma?', {
            layers: 'OI.OrthoimageCoverage',
            format: 'image/jpeg',
            transparent: true,
            continuousWorld : true,
        });
        raster_group.addLayer(overlay_Ortofoto1);
        function pop_ZonasUrbanas2(feature, layer) {
        }

        function doStyleZonasUrbanas2(feature) {
            return {
                weight: 0.26,
                color: '#000000',
                fillColor: '#e31a1c',
                dashArray: '',
                lineCap: 'square',
                lineJoin: 'bevel',
                opacity: 0.5,
                fillOpacity: 0.5
            };
        }
        var json_ZonasUrbanas2JSON = new L.geoJson(json_ZonasUrbanas2, {
            onEachFeature: pop_ZonasUrbanas2,
            style: doStyleZonasUrbanas2
        });
        layerOrder[layerOrder.length] = json_ZonasUrbanas2JSON;
        bounds_group.addLayer(json_ZonasUrbanas2JSON);
        initialOrder[initialOrder.length] = json_ZonasUrbanas2JSON;
        feature_group.addLayer(json_ZonasUrbanas2JSON);
        function pop_TramosSenda3(feature, layer) {
            var popupContent = '<table><tr><th scope="row">Tramo</th><td>' + (feature.properties['Tramo'] !== null ? Autolinker.link(String(feature.properties['Tramo'])) : '') + '</td></tr></table>';
            layer.bindPopup(popupContent);
        }

        function doStyleTramosSenda3(feature) {
			switch (feature.properties.Tramo) {
                case '1: Cueva Huerta - Entrago':
                    return {
                    color: '#fb9a99',
                    weight: '7.44',
                    dashArray: '',
                    lineCap: 'square',
                    lineJoin: 'bevel',
                    opacity: '1.0',
                };
                break;

                case '2: Entrago - Caranga de Abajo':
                    return {
                    color: '#6452e6',
                    weight: '7.44',
                    dashArray: '',
                    lineCap: 'square',
                    lineJoin: 'bevel',
                    opacity: '1.0',
                };
                break;

                case '3: Caranga de Abajo - Embalse Valdemurio':
                    return {
                    color: '#23b5c8',
                    weight: '7.44',
                    dashArray: '',
                    lineCap: 'square',
                    lineJoin: 'bevel',
                    opacity: '1.0',
                };
                break;

                case '4: Caranga de Abajo - Área de Buyera':
                    return {
                    color: '#ff7f00',
                    weight: '7.44',
                    dashArray: '',
                    lineCap: 'square',
                    lineJoin: 'bevel',
                    opacity: '1.0',
                };
                break;

            }
        }
        var json_TramosSenda3JSON = new L.geoJson(json_TramosSenda3, {
            onEachFeature: pop_TramosSenda3,
            style: doStyleTramosSenda3
        });
        layerOrder[layerOrder.length] = json_TramosSenda3JSON;
        bounds_group.addLayer(json_TramosSenda3JSON);
        initialOrder[initialOrder.length] = json_TramosSenda3JSON;
        feature_group.addLayer(json_TramosSenda3JSON);
        function pop_TramosCompartidosConVehculos4(feature, layer) {
            var popupContent = '<table><tr><th scope="row">id</th><td>' + (feature.properties['id'] !== null ? Autolinker.link(String(feature.properties['id'])) : '') + '</td></tr><tr><th scope="row">Tramo</th><td>' + (feature.properties['Tramo'] !== null ? Autolinker.link(String(feature.properties['Tramo'])) : '') + '</td></tr><tr><th scope="row">EtiqTramo</th><td>' + (feature.properties['EtiqTramo'] !== null ? Autolinker.link(String(feature.properties['EtiqTramo'])) : '') + '</td></tr></table>';
            layer.bindPopup(popupContent);
        }

        function doStyleTramosCompartidosConVehculos4(feature) {
            return {
                weight: 7.44,
                color: '#ffff00',
                dashArray: '',
                lineCap: 'square',
                lineJoin: 'bevel',
                opacity: 1.0
            };
        }
        var json_TramosCompartidosConVehculos4JSON = new L.geoJson(json_TramosCompartidosConVehculos4, {
            onEachFeature: pop_TramosCompartidosConVehculos4,
            style: doStyleTramosCompartidosConVehculos4
        });
        layerOrder[layerOrder.length] = json_TramosCompartidosConVehculos4JSON;
        bounds_group.addLayer(json_TramosCompartidosConVehculos4JSON);
        initialOrder[initialOrder.length] = json_TramosCompartidosConVehculos4JSON;
        feature_group.addLayer(json_TramosCompartidosConVehculos4JSON);
        function pop_LugaresdeInteres5(feature, layer) {
            var popupContent = '<table><tr><th scope="row">Tipo</th><td>' + (feature.properties['Tipo'] !== null ? Autolinker.link(String(feature.properties['Tipo'])) : '') + '</td></tr><tr><th scope="row">Descrip</th><td>' + (feature.properties['Descrip'] !== null ? Autolinker.link(String(feature.properties['Descrip'])) : '') + '</td></tr><tr><th scope="row">Tramo</th><td>' + (feature.properties['Tramo'] !== null ? Autolinker.link(String(feature.properties['Tramo'])) : '') + '</td></tr><tr><th scope="row">Foto</th><td>' + (feature.properties['Foto'] !== null ? Autolinker.link(String(feature.properties['Foto'])) : '') + '</td></tr></table>';
            layer.bindPopup(popupContent);
        }

        function doStyleLugaresdeInteres5() {
            return {
                radius: 5.0,
                fillColor: '#ee00ef',
                color: '#000000',
                weight: 0.0,
                opacity: 1.0,
                dashArray: '',
                lineCap: 'butt',
                lineJoin: 'miter',
                fillOpacity: 1.0
            }
        }
        function doPointToLayerLugaresdeInteres5(feature, latlng) {
            return L.circleMarker(latlng, doStyleLugaresdeInteres5())
        }
        var json_LugaresdeInteres5JSON = new L.geoJson(json_LugaresdeInteres5, {
            onEachFeature: pop_LugaresdeInteres5, 
            pointToLayer: doPointToLayerLugaresdeInteres5
            });
        layerOrder[layerOrder.length] = json_LugaresdeInteres5JSON;

        bounds_group.addLayer(json_LugaresdeInteres5JSON);
        initialOrder[initialOrder.length] = json_LugaresdeInteres5JSON;
        feature_group.addLayer(json_LugaresdeInteres5JSON);
        function pop_Cruces6(feature, layer) {
        }

        function doStyleCruces6() {
            return {
                radius: 5.0,
                fillColor: '#e31a1c',
                color: '#000000',
                weight: 0.0,
                opacity: 1.0,
                dashArray: '',
                lineCap: 'butt',
                lineJoin: 'miter',
                fillOpacity: 1.0
            }
        }
        function doPointToLayerCruces6(feature, latlng) {
            return L.circleMarker(latlng, doStyleCruces6())
        }
        var json_Cruces6JSON = new L.geoJson(json_Cruces6, {
            onEachFeature: pop_Cruces6, 
            pointToLayer: doPointToLayerCruces6
            });
        layerOrder[layerOrder.length] = json_Cruces6JSON;

        bounds_group.addLayer(json_Cruces6JSON);
        initialOrder[initialOrder.length] = json_Cruces6JSON;
        feature_group.addLayer(json_Cruces6JSON);
        raster_group.addTo(map);
        feature_group.addTo(map);
        var baseMaps = {'OSM': basemap0};
        L.control.layers(baseMaps,{'<img src="legend/Cruces6.png" /> Cruces': json_Cruces6JSON,'<img src="legend/LugaresdeInteres5.png" /> Lugares de Interes': json_LugaresdeInteres5JSON,'<img src="legend/TramosCompartidosConVehculos4.png" /> Tramos Compartidos Con Vehículos': json_TramosCompartidosConVehculos4JSON,'TramosSenda<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="legend/TramosSenda3_Tramo1CuevaHuertaEntrago.png" /> Tramo 1: Cueva Huerta - Entrago<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="legend/TramosSenda3_Tramo2EntragoCarangadeAbajo.png" /> Tramo 2: Entrago - Caranga de Abajo<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="legend/TramosSenda3_Tramo3CarangadeAbajoEmbalseValdemurio.png" /> Tramo 3: Caranga de Abajo - Embalse Valdemurio<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="legend/TramosSenda3_Tramo4CarangadeAbajoreadeBuyera.png" /> Tramo 4: Caranga de Abajo - Área de Buyera<br />': json_TramosSenda3JSON,'<img src="legend/ZonasUrbanas2.png" /> Zonas Urbanas': json_ZonasUrbanas2JSON,"Ortofoto": overlay_Ortofoto1,"Ver Mapa": overlay_VerMapa0,},{collapsed:false}).addTo(map);
        map.locate({setView: true, maxZoom: 16});
        function onLocationFound(e) {
            var radius = e.accuracy / 2;
            L.marker(e.latlng).addTo(map)
            .bindPopup("You are within " + radius + " meters from this point")
            .openPopup();
            L.circle(e.latlng, radius).addTo(map);
        }
        map.on('locationfound', onLocationFound);
        L.control.scale({options: {position: 'bottomleft', maxWidth: 100, metric: true, imperial: false, updateWhenIdle: false}}).addTo(map);
        stackLayers();
        map.on('overlayadd', restackLayers);
        </script>
    </body>
</html>