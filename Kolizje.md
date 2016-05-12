## Klasa CollisionSystem
Klasa udostępniająca funkcje do sprawdzania kolizji pomiędzy dwoma figurami.
### boolean isCollision( ArrayList< PVector> shape1, ArrayList< PVector > shape2 )
Funkcja sprawdza czy krawędź figury `shape2` przecina jakąś krawędź figury `shape1`.   
**Atrybuty**  
`shape1` - tablica wierzchołków pierwszej figury.  
`shape2` - tablica wierzchołków drugiej figury.  
**Zwracana wartość**  
`boolean` - prawda jeśli wykryto przecięcie, fałsz w przeciwnym wypadku.      

### boolean isContaining( ArrayList< PVector> shape, PVector point )
Funkcja sprawdza czy punkt `point` leży wewnątrz figury `shape`.  
**Atrybuty**  
`shape` - tablica wierzchołków figury.  
`point` - współrzędne punktu.  
**Zwracana wartość**  
`boolean` - prawda jeśli punkt leży wewnątrz figury `shape`, fałsz w przeciwnym wypadku.  

### boolean isContaining( ArrayList< PVector> shape1, ArrayList< PVector > shape2 )
Funkcja sprawdza czy jeden z wierzchołków figury `shape1` leży wewnątrz figury `shape2`.   
**Atrybuty**  
`shape1` - tablica wierzchołków pierwszej figury.  
`shape2` - tablica wierzchołków pierwszej figury.   
**Zwracana wartość**  
`boolean` - prawda jeśli jeden z wierzchołków figury `shape2` leży wewnątrz figury `shape1`, fałsz w przeciwnym wypadku.    