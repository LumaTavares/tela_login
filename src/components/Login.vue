<template>
  <router-view></router-view>
  <div class="login">
    <!-- container principal -->
    <div class="login-container">
      <div class="tudo">
        <!-- formulário -->
        <div class="login-form">
          <h1 class="login-text">Login</h1>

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
            placeholder="Enter your password"
          >

          <div class="options">
            <label>
              <input type="checkbox" v-model="keepLoggedIn" />Keep me logged in
            </label>
            <a href="#">Forgot Password?</a>
          </div>
        
          <button class="btn-login" @click="login">Sign In</button>

          <p class="singup-text">
            Don't have an account yet?
            <router-link to="/register">Sign up</router-link>
          </p>
        </div>
    </div>

      <!--imagem-->
      <div class="container-img">
        <div class="login-banner">
          <h2>ZEPPELIN</h2>
          <p>
            dolor sit amet, consectetur adipiscing elit.
          </p>
          <img src=""  alt="Ilustração" class="banner-img"/>

          <div class="logos">
            <img src="" alt="LEDS"/>
            <img src="" alt="IFES"/>
            </div>
        </div>
      </div>
    </div>
  </div>
</template>

