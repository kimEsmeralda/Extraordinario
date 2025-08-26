<template>
  <div class="login-container">
    <h2 class="form-title">Iniciar Sesión</h2>
    <form @submit.prevent="login" class="login-form">
      <div class="form-group">
        <label for="email">Correo Electrónico:</label>
        <input type="email" id="email" v-model="email" required />
      </div>
      <div class="form-group">
        <label for="password">Contraseña:</label>
        <input type="password" id="password" v-model="password" required />
      </div>
      <button type="submit" class="login-button">Entrar</button>
    </form>
    <div v-if="error" class="error-message">{{ error }}</div>
    <p class="forgot-password">
      <router-link to="/forgot-password">¿Olvidaste tu contraseña?</router-link>
    </p>
     <p class="register-link">
      ¿No tienes una cuenta? <router-link to="/registro">Regístrate</router-link>
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import axios from 'axios';

const email = ref('');
const password = ref('');
const error = ref('');
const router = useRouter();

const login = async () => {
  error.value = '';
  try {
    const response = await axios.post('http://127.0.0.1:8000/api/login', {
      email: email.value,
      password: password.value,
    });
    
    // Guarda el token y el rol
    localStorage.setItem('authToken', response.data.token);
    localStorage.setItem('userRole', response.data.user.role); 

    // Redirige al panel correspondiente
    if (response.data.user.role === 'admin') {
      router.push('/admin');
    } else {
      router.push('/dashboard');
    }

  } catch (err) {
    if (err.response && err.response.data.message) {
      error.value = err.response.data.message;
    } else {
      error.value = 'Ocurrió un error al iniciar sesión. Intenta de nuevo.';
    }
  }
};
</script>

<style scoped>
.login-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background-color: #f0f2f5;
  font-family: Arial, sans-serif;
}

.form-title {
  font-size: 2.5em;
  color: #333;
  margin-bottom: 20px;
}

.login-form {
  background: white;
  padding: 40px;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: #555;
}

.form-group input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 5px;
  box-sizing: border-box;
}

.login-button {
  width: 100%;
  padding: 12px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 1em;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.login-button:hover {
  background-color: #0056b3;
}

.error-message {
  color: #d9534f;
  background-color: #f2dede;
  border: 1px solid #ebccd1;
  padding: 10px;
  border-radius: 5px;
  margin-top: 20px;
  width: 100%;
  max-width: 400px;
  text-align: center;
}

.forgot-password {
  margin-top: 15px;
  font-size: 0.9em;
}

.forgot-password a {
  color: #007bff;
  text-decoration: none;
}

.forgot-password a:hover {
  text-decoration: underline;
}
</style>