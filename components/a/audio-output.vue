<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m5q-6vbrf.css';
import '../../css/y/y58k7bb-w.css';
import '../../css/l/l5goj9tdn.css';
import '../../css/l/lw5q9cc5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m5q-6vbrf"/><circle class="y58k7bb-w"/><circle class="l5goj9tdn"/><line x1="16" x2="21" y1="12" y2="12"/><path class="lw5q9cc5m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:audio-output" /></template>
