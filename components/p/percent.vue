<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d9u03bx1c.css';
import '../../css/v/vpm8j5w2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="18.5" x2="5.5" y1="5.5" y2="18.5"/><circle class="d9u03bx1c"/><circle class="vpm8j5w2h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:percent" /></template>
