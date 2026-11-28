<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const email = ref('')
const senha = ref('')
const erro = ref('')

function fazerLogin() {
  if (email.value === 'admin@teste.com' && senha.value === '123456') {
    localStorage.setItem('usuario', email.value)
    router.push('/catalogo')
  } else {
    erro.value = 'Email ou senha inválidos.'
  }
}
</script>

<template>
  <div class="login-container">
    <div class="login-box">
      <h1>Login</h1>
      <form @submit.prevent="fazerLogin">
        <label>Email</label>
        <input v-model="email" type="email" placeholder="admin@teste.com" required />

        <label>Senha</label>
        <input v-model="senha" type="password" placeholder="123456" required />

        <p v-if="erro" class="erro">{{ erro }}</p>

        <button type="submit">Entrar</button>
      </form>
    </div>
  </div>
</template>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: #f0fdf4;
}

.login-box {
  background: white;
  padding: 32px;
  border-radius: 8px;
  border: 1px solid #bbf7d0;
  width: 100%;
  max-width: 360px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

h1 {
  text-align: center;
  color: #16a34a;
  margin-bottom: 24px;
}

label {
  display: block;
  margin-bottom: 4px;
  font-weight: bold;
  color: #374151;
}

input {
  width: 100%;
  padding: 10px;
  margin-bottom: 16px;
  box-sizing: border-box;
  font-size: 16px;
  border: 2px solid #86efac;
  border-radius: 4px;
}

button {
  width: 100%;
  padding: 10px;
  background: #16a34a;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #15803d;
}

.erro {
  color: #dc2626;
  margin-bottom: 12px;
  text-align: center;
}
</style>
