Importa gioco
Importa casuale
import sys
pygame.init()

SCHERMO=pygame.display.set_mode((1024,576))
clock=pygame.time.Clock()
fas=60

sfondo1=pygame.image.load('foto/sfondo senza montagne.png').convert()
sfondo1=pygame.transform.scale(sfondo1,(1024,576))

def oggetti():
    SCHERMO.blit(sfondo1,(0,0))
    
while True:

    oggetti()
    pygame.display.update () 
    clock.tick(fas)  
