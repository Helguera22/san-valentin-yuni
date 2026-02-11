<template>
  <div id="app" :style="backgroundStyle">
    
    <div v-if="!mostrandoPregunta" class="contenedor-sobre" @click="abrirSobre">
      <div class="sobre-imagen-wrapper">
        <img src="@/assets/sobre-hueso.png" alt="Sobre" class="img-sobre">
      </div>
      <p class="instruccion-abrir">Haz click para abrir</p>
    </div>

    <div v-if="mostrandoPregunta && !mostrandoMensaje" class="contenedor-pregunta">
      <img src="@/assets/corazon-pixel.png" alt="Corazón" class="img-corazon-pixel">
      
      <h1>¿Quieres ser mi San Valentín?</h1>
      
      <div class="botones">
        <button id="btnSi" @click="aceptar">SÍ</button>
        <button 
          id="btnNo" 
          @mouseover="moverBoton" 
          :style="estiloBotonNo"
        >
          NO
        </button>
      </div>
    </div>

    <div v-if="mostrandoMensaje" class="modal-overlay">
      <div class="modal-content">
        <h2>¡SABÍA QUE DIRÍAS QUE SÍ SOLECITO! ❤️</h2>
        <p>Me hiciste el día mucho más felíz.</p>
        <img 
          src="https://media0.giphy.com/media/v1.Y2lkPWVjZjA1ZTQ3MjB2Nzdtejd5ejE2ZGp0YnR0aTF3aDhwcGh4dm52Z2szYTcyaDJ3YyZlcD12MV9naWZzX3NlYXJjaCZjdD1n/aN7qg1uheOcEEL9ZgY/200.webp" 
          alt="Éxito"
          class="img-popup"
        >
        <br>
        <button class="btn-cerrar" @click="mostrandoCarta = true">VER CARTA</button>
      </div>
    </div>

    <CartaYuni v-if="mostrandoCarta" @cerrar="mostrandoCarta = false" />

  </div>
</template>

<script>
import CartaYuni from './components/CartaYuni.vue'; // Importación

export default {
  components: { CartaYuni }, // Registro
  data() {
    return {
      mostrandoPregunta: false,
      mostrandoMensaje: false,
      mostrandoCarta: false, // Nuevo estado
      posicionNo: { x: null, y: null }
    };
  },
  // ... (tus computed y methods se mantienen igual)
  computed: {
    estiloBotonNo() {
      if (this.posicionNo.x === null) return {};
      return { position: 'fixed', left: `${this.posicionNo.x}px`, top: `${this.posicionNo.y}px`, zIndex: 999 };
    },
    backgroundStyle() {
      return { backgroundColor: '#ffdeeb', height: '100vh', display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: "'Press Start 2P', cursive", overflow: 'hidden' };
    }
  },
  methods: {
    abrirSobre() { this.mostrandoPregunta = true; },
    moverBoton() {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      this.posicionNo = { x, y };
    },
    aceptar() { this.mostrandoMensaje = true; },
    // Eliminamos reiniciar() o lo dejamos si lo necesitas para otra cosa
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

/* Configuración para que las imágenes se vean nítidas (estilo pixel) */
img {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}

/* ESTILOS DEL SOBRE */
.sobre-imagen-wrapper {
  position: relative;
  width: 300px; /* Ajusta según el tamaño de tu PNG */
  display: flex;
  justify-content: center;
  align-items: center;
}

.img-sobre {
  width: 100%;
  height: auto;
}

.contenido-texto-sobre {
  position: absolute;
  top: 55%; /* Ajusta esto para que el texto caiga dentro del sobre */
  width: 80%;
}

.texto-sobre {
  color: #4a4a4a;
  font-size: 0.6rem;
  text-align: center;
  line-height: 1.4;
}

.contenedor-sobre {
  cursor: pointer;
  animation: pulse 1.5s infinite alternate;
  text-align: center;
}

/* ESTILOS DE LA PREGUNTA */
.contenedor-pregunta {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.img-corazon-pixel {
  width: 80px;
  margin-bottom: 20px;
  animation: latido 0.6s infinite alternate;
}

h1 {
  color: #ff0040;
  font-size: 1rem;
  margin: 20px;
  max-width: 80%;
}

.botones {
  display: flex;
  gap: 20px;
}

button {
  padding: 15px 20px;
  font-family: 'Press Start 2P', cursive;
  border: 4px solid #000;
  box-shadow: 4px 4px 0px #000;
  cursor: pointer;
}

#btnSi { background: #4CAF50; color: white; }
#btnNo { background: #f44336; color: white; transition: 0.1s; }

/* MODAL */
.modal-overlay {
  position: fixed;
  top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1001;
}

.modal-content {
  background: white;
  padding: 30px;
  border: 6px solid #ff0040;
  text-align: center;
  max-width: 400px;
}

.img-popup {
  width: 150px;
  margin: 20px 0;
}

/* ANIMACIONES */
@keyframes latido {
  to { transform: scale(1.15); }
}
@keyframes pulse {
  to { transform: scale(1.05); }
}
@keyframes parpadeo {
  50% { opacity: 0.5; }
}

.instruccion-abrir {
  margin-top: 20px;
  font-size: 0.5rem;
  animation: parpadeo 1.5s infinite;
}
</style>