<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfyjdg7nq.css';
import '../../css/f/fjjtnn60r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sfyjdg7nq"/><line x1="4.75" x2="10.25" y1="14.5" y2="14.5"/><path class="fjjtnn60r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:read-aloud" /></template>
