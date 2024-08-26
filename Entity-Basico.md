# Entity Básico


Clase Icono

```java
@Entity
public class Icono {
@Id(strategy = GenerationType.AUTO)
private Long idicono;
@Column
private String icono;

@Embedded
List<ActionHistory> actionHistory;

//

}

```

Añadiendo anotaciones




