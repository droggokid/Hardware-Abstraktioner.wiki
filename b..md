Opdatér din interrupt service routine (se LDD3 side 270 (udelad dog den sidste parameter som vist nedenfor)).

 static irqreturn_t mygpio_isr(int irq, void *dev_id) {
 // YOUR CODE HERE
 return IRQ_HANDLED;
 }

Routinen skal i denne delopgave blot indeholde en printk("IRQ event at irq line: %i\n", irq); således at vi kan se at den faktisk bliver kaldt. Pil det gamle modul ud og indsæt det nye i kernen. Tryk og slip knappen og se om det kommer ud. Brug evt. dmesg til se udskriften. Kommer der et enkelt event når vi trykker på knappen? Hvad sker der hvis vi ændrer på flagene i request_irq()?

Bemærk det at benytte printk() i en ISR IKKE er smart og er normalt ikke noget der må gøres! Vi vælger alligvel at gøre det her da det er den letteste og hurtigste måde at se om det vi har lavet rent faktisk virker. Derfor skal den også fjernes så snart I har overbevist jer selv om at jeres ISR routine virker. Men hvorfor bør man ikke have en _printk() i sin ISR?_

<pre><code class="cpp">


static irqreturn_t mygpio_isr(int irq, void *dev_id) {
  printk(KERN_INFO "Assigned IRQ line: %d\n", irq);
  return IRQ_HANDLED;
}



</code></pre>