<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tex5rw-bk.css';
import '../../css/j/jwv7csbug.css';
import '../../css/m/m12ieqboz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tex5rw-bk"/><path class="jwv7csbug"/><path class="m12ieqboz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wallet-minimal-duotone" /></template>
