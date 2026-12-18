<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jm7stibzk.css';
import '../../css/q/ql5fimzoc.css';
import '../../css/g/gti-dcb3s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jm7stibzk"/><path class="ql5fimzoc"/><line x1="12" x2="12" y1="7.5" y2="20.5"/><path class="gti-dcb3s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gift" /></template>
