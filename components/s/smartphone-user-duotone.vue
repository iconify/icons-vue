<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vkl-jnj0i.css';
import '../../css/k/kw9vwzbec.css';
import '../../css/l/l4oz8yd2d.css';
import '../../css/g/gvkb_9spu.css';
import '../../css/o/ogv6r7b2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vkl-jnj0i"/><path class="kw9vwzbec"/><path class="l4oz8yd2d"/><path class="gvkb_9spu"/><path class="ogv6r7b2c"/><path class="kw9vwzbec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:smartphone-user-duotone" /></template>
