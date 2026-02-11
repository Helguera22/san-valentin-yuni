<template>
  <div class="modal-overlay">
    <div class="carta-8bit">
      <div v-if="!puedeVerCarta" class="countdown-section">
        <h3>Falta poco para que puedas leerla...</h3>
        <div class="reloj-pixel">{{ tiempoRestante }}</div>
        <p class="nota-espera">Disponible el 14 de Febrero</p>
        <button class="btn-retro" @click="$emit('cerrar')">VOLVER</button>
      </div>
      
      <div v-else class="contenido-carta">
        <h2>Para mi solecito...</h2>
        <div class="texto-carta">
          Yuni, <br><br>
          No puedo explicar con palabras la sonrisa que tengo al escribirte esto,
          ¡Estamos a punto de pasar nuestro primer 14 de Febrero juntos!
          Quiero que sepas que eres oficialmente una de las perosnas más importantes
          de mi vida y a quien quisiera tener cerca siempre. Es por eso que en este
          día, quiero que recibas una parte de mi como promesa de mi lealtad hacia
          lo que hoy por hoy, es el vínculo más grande de mi vida. Aún no conocemos
          mucho del otro, pero eso es lo emocionante. <br><br>
          
          "Tu suerte y la mía, se ven unidas en este día. No hace falta detallar,
          lo que en nuestro interior podemos hallar." <br><br>
          Con amor: -MH ❤️
        </div>
        <button class="btn-retro" @click="$emit('cerrar')">CERRAR</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      tiempoRestante: '',
      puedeVerCarta: false,
      intervalo: null
    };
  },
  mounted() {
    this.iniciarCountdown();
  },
  beforeUnmount() {
    clearInterval(this.intervalo);
  },
  methods: {
    iniciarCountdown() {
      const fechaMeta = new Date('February 14, 2026 00:00:00').getTime();
      
      const calcular = () => {
        const ahora = new Date().getTime();
        const distancia = fechaMeta - ahora;

        if (distancia <= 0) {
          this.puedeVerCarta = true;
          clearInterval(this.intervalo);
        } else {
          const d = Math.floor(distancia / (1000 * 60 * 60 * 24));
          const h = Math.floor((distancia % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
          const m = Math.floor((distancia % (1000 * 60 * 60)) / (1000 * 60));
          const s = Math.floor((distancia % (1000 * 60)) / 1000);
          this.tiempoRestante = `${d}d ${h}h ${m}m ${s}s`;
        }
      };
      calcular();
      this.intervalo = setInterval(calcular, 1000);
    }
  }
};
</script>

<style scoped>
.carta-8bit {
  background: #fdf6e3;
  border: 6px solid #000;
  padding: 25px;
  max-width: 320px;
  text-align: center;
  box-shadow: 8px 8px 0px rgba(0,0,0,0.2);
  font-family: 'Press Start 2P', cursive;
}
.reloj-pixel {
  font-size: 0.8rem;
  color: #ff0040;
  margin: 20px 0;
  padding: 10px;
  border: 3px dashed #000;
  line-height: 1.5;
}
.texto-carta {
  font-size: 0.6rem;
  line-height: 1.8;
  color: #5c4033;
  text-align: left;
  margin: 20px 0;
}
h3 { font-size: 0.6rem; line-height: 1.5; }
h2 { font-size: 0.8rem; color: #ff0040; }
.nota-espera { font-size: 0.4rem; color: #888; margin-bottom: 15px; }
.btn-retro {
  padding: 10px;
  font-family: 'Press Start 2P', cursive;
  font-size: 0.5rem;
  background: #000;
  color: #fff;
  border: none;
  cursor: pointer;
}
</style>