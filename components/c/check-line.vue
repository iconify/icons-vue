<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jnea9viis.css';
import '../../css/s/smhoswbwd.css';
import '../../css/o/o_9bg2b9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jnea9viis"/><path class="smhoswbwd"/><path class="o_9bg2b9u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:check-line" /></template>
