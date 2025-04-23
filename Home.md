## Mejores Prácticas

### Uso de locators orientados a la interfaz de usuario

Los frameworks basados en selenium localizan los elementos usando CSS o XPATH. Estos selectores están atados a la estructura del DOM que puede llegar a cambiar con frecuencia y esto hace que nuestros test se rompan fácilmente. Para evitar este problema podemos utilizar ___Serenity Page Elements___, los cuales están orientados a la interfaz de usuario.

Por ejemplo si tenemos el siguiente elemento web:

```html
<input type="submit" class="btn btn-primary" value="Find Flights">
```

- Buscando elemento con CSS o XPATH

```java
public static final Target BUTTON_FIND_FLIGHTS = Target.the("Botón Buscar Vuelo").locatedBy("css:input[value='Find Flights']");
```

```java
public static final Target BUTTON_FIND_FLIGHTS = Target.the("Botón Buscar Vuelo").locatedBy("xpath://input[@value='Find Flights']");
```

Utilizando los ___Page Elements___ nuestros test son resilientes debido a que no basamos la búsqueda en estructuras fijas sino que buscamos los elementos como lo ve el usuario

- Búsqueda mediante Page Elements

```java
public static final Target BUTTON_FIND_FLIGHTS = Button.withText("Find Flights").called("Botón Buscar Vuelo");
```

### Uso de locators dentro de shadow DOM

Para poder buscar e interactuar con elementos dentro de los shadow DOM veamos el siguiente ejemplo extraído de la documentación oficial de Serenity BDD

```html
<pre>
    <div id="shadow-host">
        #shadow-root
        <input id="ShadowedInput"/>
    </div>
```

Para buscarlo en la consola del navegador lo podemos hacer con la siguiente query:

`document.querySelector('#shadow-host').shadowRoot.querySelector('#ShadowedInput')`

En donde el primer elemento es el shadow host y el segundo elemento es el que queremos localizar dentro del shadow DOM

Una vez localizado el elemento host y el elemento target podemos armar el selector de la siguiente manera:

```java
public static final Target WEB_SHADOW_ELEMENT= Target.the("Elemento Web a Interactuar").located(ByShadow.cssSelector("#ShadowedInput","#shadow-host"));
```




> [!NOTE] 
> * Para más información consultar la [documentación oficial](https://serenity-bdd.github.io/docs/guide/page_elements)
>

## Funcionalidades avanzadas

### Abrir una nueva pestaña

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

### Implementar espera forzada

Para implementar la función sleep podemos usar el siguiente código:

```java
try {
    Thread.sleep(5000);
} catch (InterruptedException e) {
    e.printStackTrace();
}
```

### Cambiar atributos de estilo

Para cambiar atributos de estilo podemos utilizar el siguiente código

- Utilizando ___WebElement___

```java
JavascriptExecutor js = (JavascriptExecutor) getDriver();
WebElement element = getDriver().findElement(By.xpath("//tbody/tr[1]/td[1]/input[1]"));
js.executeScript("arguments[0].setAttribute('style', 'border-color:red')", element);
```

- Utilizando ___Target___

```java
//Target
public static final Target BUTTON_CHOOSE_FLIGHT = Target.the("Boton Elegir Vuelo").locatedBy("//tbody/tr[1]/td[1]/input[1]");

//Reemplazo
WebElement element = getDriver().findElement(By.xpath(BUTTON_CHOOSE_FLIGHT.getCssOrXPathSelector()));
((JavascriptExecutor)getDriver()).executeScript("arguments[0].setAttribute('style', 'border-color:red')", element);
```

### Capturar tráfico de red

Para capturar el tráfico de red debemos configurar la capability `"goog:loggingPrefs"  {"performance": "ALL"}` en el archivo `src/test/resources/serenity.conf`

Una vez realizada esta configuración podremos capturar todo el tráfico como se muestra a continuación:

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

### Capturar mensajes de la consola del navegador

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

