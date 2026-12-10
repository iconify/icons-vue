<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="nqiulpz7a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:document-theme-20-regular" /></template>
<style>
.nqiulpz7a {
  fill: currentColor;
  d: path("M14 2a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2zM6 3a1 1 0 0 0-1 1v12a1 1 0 0 0 1 1h8a1 1 0 0 0 1-1V4a1 1 0 0 0-1-1zm1.625 11c.207 0 .375.168.375.375v.75a.375.375 0 0 1-.375.375h-.75a.375.375 0 0 1-.375-.375v-.75c0-.207.168-.375.375-.375zm2.75 0c.207 0 .375.168.375.375v.75a.375.375 0 0 1-.375.375h-.75a.375.375 0 0 1-.375-.375v-.75c0-.207.168-.375.375-.375zm2.75 0c.207 0 .375.168.375.375v.75a.375.375 0 0 1-.375.375h-.75a.375.375 0 0 1-.375-.375v-.75c0-.207.168-.375.375-.375zM10 4.5a.5.5 0 0 1 .453.29l3.25 7a.5.5 0 0 1-.906.42L11.77 10H8.23l-1.027 2.21a.5.5 0 0 1-.906-.42l3.25-7l.034-.063A.5.5 0 0 1 10 4.5M8.693 9h2.614L10 6.187z");
}

</style>
