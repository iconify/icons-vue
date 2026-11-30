<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i_l57ubkn.css';
import '../../css/u/upb5-yb6k.css';
import '../../css/f/fo9gk428h.css';
import '../../css/p/pknklcb3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i_l57ubkn"/><path class="upb5-yb6k"/><path class="i_l57ubkn"/><path class="fo9gk428h"/><path class="pknklcb3b"/><path class="upb5-yb6k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:joystick-duotone" /></template>
