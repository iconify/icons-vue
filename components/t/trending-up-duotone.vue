<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x_9l2gbxf.css';
import '../../css/x/xi8bb8bzp.css';
import '../../css/m/m-74qt9ow.css';
import '../../css/z/z_a_9ibpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x_9l2gbxf"/><path class="xi8bb8bzp"/><path class="m-74qt9ow"/><path class="z_a_9ibpc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:trending-up-duotone" /></template>
