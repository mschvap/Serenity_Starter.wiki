# Mejores Practicas  
  
  

## Uso de locators orientados a la interfaz de usuario

Los frameworks basados en selenium localizan los elementos usando CSS o XPATH. Estos selectores están atados al DOM que puede llegar a cambiar con frecuencia y esto hace que nuestros test sean inestables. Para evitar este problema podemos utilizar Serenity Page Elements, los cuales están orientados a la interfaz de usuario.

Por ejemplo si tenemos el siguiente elemento web:

```html
<label class="cf59a1f59 no-js c6fb1f00d ca974173a" for="username">Correo electrónico*</label>
<input class="input c19ad00c3 c30d9afca" inputmode="email" name="username" id="username" type="text" value="" required="" autocomplete="email" autocapitalize="none" spellcheck="false" autofocus="">
```

Si buscamos el elemento con CSS o XPATH utilizamos el siguiente locator:

```java
public static final Target INPUT_USUARIO_LOGIN = Target.the("Input de usuario").located(By.id("username"));
```

Mediante Page Elements 

```java
public static final Target INPUT_USUARIO_LOGIN = InputField.withLabel("Correo electrónico*").called("Input de usuario");
```

# Funcionalidades avanzadas


## Abrir una nueva pestaña

Para abrir una nueva pestaña y cambiar el contexto debemos escribir el siguiente código:

```java
((JavascriptExecutor)getDriver()).executeScript("window.open()");
ArrayList<String> tabs = new ArrayList<String>(getDriver().getWindowHandles());
getDriver().switchTo().window(tabs.get(1));
getDriver().get(site);

for (String winHandle : getDriver().getWindowHandles()) {
    getDriver().switchTo().window(winHandle);
}
```

## Capturar trafico de red

Para capturar el trafico de red debemos configurar la capability `"goog:loggingPrefs"  {"performance": "ALL"}` en el archivo `src/test/resources/serenity.conf`

Una vez realizada esta configuración podremos capturar todo el trafico como se muestra a continuación:

```java
List<LogEntry> entries = getDriver().manage().logs().get(LogType.PERFORMANCE).getAll();
System.out.println(entries.size() + " " + LogType.PERFORMANCE + " log entries found");
```
Si queremos visualizar todos los registros podemos hacerlo con el siguiente código:

```java
for (LogEntry entry : entries) {
    System.out.println(new Date(entry.getTimestamp()) + " " + entry.getLevel() + " " + entry.getMessage());
}
```

## Capturar mensajes de la consola del navegador

Para capturar los mensajes de la consola debemos configurar la capability `"goog:loggingPrefs"  {"browser": "ALL"}` en el archivo `src/test/resources/serenity.conf`

Una vez realizada esta configuración podremos capturar todos los mensajes como se muestra a continuación:

```java
List<LogEntry> entries = getDriver().manage().logs().get(LogType.BROWSER).getAll();
System.out.println(entries.size() + " " + LogType.BROWSER+ " log entries found");
```
Si queremos visualizar todos los registros podemos hacerlo con el siguiente código:

```java
for (LogEntry entry : entries) {
    System.out.println(new Date(entry.getTimestamp()) + " " + entry.getLevel() + " " + entry.getMessage());
}
```

# Mejores Practicas

