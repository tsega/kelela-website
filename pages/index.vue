<template>
  <div class="container mx-auto">
    <div>
      <Icon />
      <h1 class="site-name">Kelela</h1>
      <p class="site-name-2">Dermatovenereology</p>
      <p class="site-name-3">Clinic</p>
    </div>
  </div>
</template>

<script>
export default {}
</script>

<style>
body {
}

.site-name {
  @apply font-heading text-navy;

  margin: auto;
  line-height: 0.9;
  font-size: 155px;
  text-align: center;
}

.site-name-2 {
  @apply font-special text-keal text-2xl;

  margin: auto;
  line-height: 1.2;
  text-transform: uppercase;
  text-align: center;
}

.site-name-3 {
  @apply font-special text-navy;

  margin: auto;
  line-height: 1.1;
  text-transform: uppercase;
  font-size: 90px;
  text-align: center;
}
</style>
