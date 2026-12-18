<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lhn6e5m5l.css';
import '../../css/k/kknfx-b8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lhn6e5m5l"/><rect class="kknfx-b8g"/><line x1="6" x2="6" y1="17" y2="20.75"/><line x1="18" x2="18" y1="17" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:waiting-area" /></template>
