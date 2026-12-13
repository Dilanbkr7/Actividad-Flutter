# Actividad Flutter

Actividades realizadas:

1. **Tutorial oficial de Flutter** (https://docs.flutter.dev/learn/pathway/tutorial)
   - `birdle/`: juego de adivinar palabras (widgets, layout, entrada de usuario, StatefulWidget y animaciones implícitas).
   - `wikipedia_reader/`: lector de artículos aleatorios de Wikipedia (HTTP, MVVM, ChangeNotifier y ListenableBuilder).
   - `rolodex/`: agenda de contactos estilo iOS (Cupertino, LayoutBuilder, slivers y navegación).
2. **Codelab «Tu primera app de Flutter»** (https://codelabs.developers.google.com/codelabs/flutter-codelab-first?hl=es-419)
   - `namer_app/`: generador de nombres con favoritos (provider, NavigationRail y LayoutBuilder).

El informe con las capturas de pantalla está en [`informe/`](informe/).

## Capturas de pantalla

### Birdle (tutorial, parte 1)

<p>
  <img src="informe/capturas/01_birdle_hola_mundo.png" alt="hola mundo" height="320">
  <img src="informe/capturas/02_birdle_widget_tile.png" alt="widget tile" height="320">
  <img src="informe/capturas/03_birdle_layout_cuadricula.png" alt="layout cuadricula" height="320">
  <img src="informe/capturas/04_birdle_textfield.png" alt="textfield" height="320">
  <img src="informe/capturas/05_birdle_final_inicio.png" alt="final inicio" height="320">
  <img src="informe/capturas/06_birdle_escribiendo.png" alt="escribiendo" height="320">
  <img src="informe/capturas/07_birdle_intento2.png" alt="intento2" height="320">
  <img src="informe/capturas/08_birdle_victoria.png" alt="victoria" height="320">
</p>

### Wikipedia Reader (tutorial, parte 2)

<p>
  <img src="informe/capturas/09_wikipedia_cargando.png" alt="cargando" height="320">
  <img src="informe/capturas/10_wikipedia_viewmodel.png" alt="viewmodel" height="320">
  <img src="informe/capturas/11_wikipedia_articulo1.png" alt="articulo1" height="320">
  <img src="informe/capturas/12_wikipedia_articulo2.png" alt="articulo2" height="320">
  <img src="informe/capturas/13_wikipedia_error.png" alt="error" height="320">
</p>

### Rolodex (tutorial, parte 3)

<p>
  <img src="informe/capturas/14_rolodex_inicio.png" alt="inicio" height="320">
  <img src="informe/capturas/15_rolodex_layout_adaptativo.png" alt="layout adaptativo" height="320">
  <img src="informe/capturas/16_rolodex_slivers.png" alt="slivers" height="320">
  <img src="informe/capturas/17_rolodex_slivers_scroll.png" alt="slivers scroll" height="320">
  <img src="informe/capturas/18_rolodex_grupos.png" alt="grupos" height="320">
  <img src="informe/capturas/19_rolodex_navegacion.png" alt="navegacion" height="320">
  <img src="informe/capturas/20_rolodex_pantalla_grande.png" alt="pantalla grande" height="320">
  <img src="informe/capturas/21_rolodex_seleccion_friends.png" alt="seleccion friends" height="320">
</p>

### Namer App (codelab)

<p>
  <img src="informe/capturas/22_namer_paso3.png" alt="paso3" height="320">
  <img src="informe/capturas/23_namer_boton_antes.png" alt="boton antes" height="320">
  <img src="informe/capturas/24_namer_boton_despues.png" alt="boton despues" height="320">
  <img src="informe/capturas/25_namer_bigcard.png" alt="bigcard" height="320">
  <img src="informe/capturas/26_namer_like.png" alt="like" height="320">
  <img src="informe/capturas/27_namer_navigationrail.png" alt="navigationrail" height="320">
  <img src="informe/capturas/28_namer_final_home.png" alt="final home" height="320">
  <img src="informe/capturas/29_namer_favoritos.png" alt="favoritos" height="320">
  <img src="informe/capturas/30_namer_pantalla_angosta.png" alt="pantalla angosta" height="320">
</p>

## Cómo ejecutar

```bash
cd birdle            # o wikipedia_reader, rolodex, namer_app
flutter pub get
flutter run -d chrome
```

Probado con Flutter 3.50.3 y Dart 3.14.3.

> Nota: las capturas se tomaron con Chrome en un entorno automatizado. En Wikipedia Reader, los artículos de las capturas son datos de ejemplo (en ese entorno no había acceso a wikipedia.org); al ejecutar la app con internet se muestran artículos reales.
