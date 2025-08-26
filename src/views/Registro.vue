<template>
  <div class="register-container">
    <h2>Registro de Usuario</h2>
    <form @submit.prevent="handleRegister">
      <div class="form-group">
        <label for="name">Nombre:</label>
        <input type="text" id="name" v-model="form.name" required>
      </div>

      <div class="form-group">
        <label for="email">Email:</label>
        <input type="email" id="email" v-model="form.email" required>
      </div>

      <div class="form-group">
        <label for="password">Contraseña:</label>
        <input type="password" id="password" v-model="form.password" required>
      </div>

      <button type="submit" :disabled="loading">
        {{ loading ? 'Registrando...' : 'Registrarse' }}
      </button>

      <p v-if="error" class="error-message">{{ error }}</p>
      <p v-if="success" class="success-message">Registro exitoso. ¡Inicia sesión!</p>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import axios from 'axios';

const router = useRouter();
const form = ref({
  name: '',
  email: '',
  password: ''
});
const loading = ref(false);
const error = ref(null);
const success = ref(false);

const handleRegister = async () => {
  loading.value = true;
  error.value = null;
  success.value = false;

  try {
    const response = await axios.post('http://127.0.0.1:8000/api/register', form.value);
    
    // Si el registro es exitoso
    if (response.data.success) {
      success.value = true;
      // Puedes redirigir al usuario al login después de un breve retraso
      setTimeout(() => {
        router.push('/login');
      }, 2000);
    }
    
  } catch (err) {
    // Manejar errores de la API
    if (err.response && err.response.data && err.response.data.message) {
      error.value = err.response.data.message;
    } else {
      error.value = 'Ocurrió un error al registrar el usuario.';
    }
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.register-container {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
}

input {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

button {
  width: 100%;
  padding: 10px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

button:disabled {
  background-color: #a5d6a7;
  cursor: not-allowed;
}

.error-message {
  color: #d9534f;
  margin-top: 10px;
  text-align: center;
}

.success-message {
  color: #5cb85c;
  margin-top: 10px;
  text-align: center;
}
</style>