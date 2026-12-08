Para la energía, nos encargamos de que fuera lo suficiente para poder dar vida a todo el proyecto, pero al momento de hacer las pruebas sin la fuente de energía como lo fue nuestras laptops que era solo para hacer las pruebas de monitoreo y funcionamiento de las partes del cofre sin alejarlo o sin moverlo de aquí para allá sin tener que cargar la laptop a todas partes. 

Para hacer esto y mostrar el prototipo que armamos, decidimos alimentarlo con una Power Bank
que alimenta a la capacidad correcta la XIAO y a todos sus componentes extras. Pero nos la entregaron descargada, y como ya necesitábamos de esa fuente de poder para mostrar el funcionamiento del proyecto, decidí irme por la vieja confiable. 

---

### Nothig GOOD

Para alimentarlo de forma práctica, lo conecté directo a mi **Nothing Phone** por USB (en modo OTG). Como los componentes consumen muy poca corriente (menos de 500 mA), el teléfono aguantó perfecto sin calentarse ni cortar la energía.

Eso sí, tengo en cuenta que para la versión final con el power bank y los capacitores grandes (2200 µF y 1000 µF) ya no podré usar el teléfono como fuente principal por el pico de arranque, y mantendré mi puente removible bien ubicado para poder programar la tarjeta con la laptop sin riesgo de cruzar voltajes.

Igual no fue muy difícil de deducir que podía conectarlo sin ningún riesgo, puesto que es de la fuente de energía que poco llega a extremos tales que queme algo o que deje de funcionar, y también por sentido común no nos engañemos jeje.

___
Para la expo, terminamos utilizando una Power bank de la marca mobo, al principio realizamos varias pruebas con una sola Xiao, pero la Power bank se apagaba después de pocos segundos, descubrimos que esta Power Bank tiene una instrucción en la cual deja de dar energía por completo si debe de dar muy poca energía, básicamente se apaga cuando detecta de un cargador no demanda mucha energía, asumiendo que el dispositivo ya se cago por completo

Esto nos llego a alarmar ya que no queríamos que este se apagara a la mitad de la presentación, afortunadamente cuando decidimos probarlo con las 2 Xiao conectadas a la Power bank, esta nunca se apago, asumimos que fue por que, al alimentar varios sensores y 2 Xiao, la Power bank nunca entro en reposo 