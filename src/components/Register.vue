<template>
  <div class="Container-singup">
    <div class="login-form">
    <h1>Create Account</h1>
    <p>Sing up to get Started!</p>
    <label for="email">E-mail*</label>
          <input
            type="email"
            id="email"
            v-model="email"
            placeholder="Enter your email"
          >
    <label for="password">Password*</label>
    <input
      type="password"
      id="password"
      v-model="password"
      placeholder="Enter your password">

       <label for="password">Confirm Password*</label>
    <input
      type="password"
      id="password"
      v-model="password"
      placeholder="Enter your password">
      <button class="btn-login" @click="login">Sign up</button>
  </div>
  </div>
</template>
