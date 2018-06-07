Welcome to the TaleVisualicer wiki!

# Resources - carpetas adicionales (algunas de las que hay)

### **mipmap:** sirve para poner los iconos según el hdpi (creo que no tiene nada que ver con el tamaño de la pantalla)
* * mipmap-hdpi: el tamaño del icono debe ser de 72x72 pixeles
* * mipmap-mdpi: el tamaño del icono debe ser de 48x48 pixeles
* * mipmap-xhdpi: el tamaño del icono debe ser de 96x96 pixeles
* * mipmap-xxhdpi: el tamaño del icono debe ser de 144x144 pixeles
* * mipmap-xxxhdpi: el tamaño del icono debe ser de 192x192 pixeles

### **layout:** donde se ponen las interfaces de la aplicación, creo que depende de la resolución
* * layout: es el general
* * layout-large:
* * layout-normal: creo que es el del mi5
* * layout-small:
* * layout-xlarge: pertenece a una tablet de 10 pulgadas

# Variables especiales (algunas de ellas)
### **Global variables:** puedes utilizar estas variables para utilizarla en toda la aplicación.
Inconvenientes: se pierde cuando se cierra la aplicación

### **SharedPreferences:** es específico de la aplicación, es decir, los datos se pierden al realizar una de las siguientes opciones:
* al desinstalar la aplicación
* al borrar los datos de la aplicación (a través de Configuración)

# Tamaño imagenes Google Play (Obligatorias)

### **Capturas de pantalla :**
Telefono: Archivo JPEG o PNG de 24 bits (no alfa). Longitud mínima para los laterales: 320 píxeles. Longitud máxima para los laterales: 3840 píxeles

### **Icono de alta resolución :**
512 x 512, Archivo PNG de 32 bits (alfa)

### **Imagen destacada :**
1024 x 500, Archivo JPG o PNG de 24 bits (no alfa)

# Menus
## Option menu
### mainActivity.cs
### mainLayout.xaml
### menumain.xml