<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/g/g988ahb1f.css';
import '../../css/k/khq8thb0s.css';
import '../../css/b/btx_tmvqx.css';
import '../../css/f/fjw6n355n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="g988ahb1f"/><path class="khq8thb0s"/><path class="btx_tmvqx"/><path class="fjw6n355n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pen-tool-duotone" /></template>
