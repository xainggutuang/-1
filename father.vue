
<template>
  <div>
    <CinemaSearchWithMap 
      :isLogin="userLoggedIn"
      :currentUser="currentUser"
      @needLogin="handleLogin"
    />
  </div>
</template>