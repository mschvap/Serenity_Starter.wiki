# Funciones avanzadas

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

