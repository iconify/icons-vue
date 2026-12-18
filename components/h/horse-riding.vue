<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c2upbrz3b.css';
import '../../css/d/dpnoktbcr.css';
import '../../css/m/mab5jgdsw.css';
import '../../css/d/dcjsukb6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c2upbrz3b"/><path class="dpnoktbcr"/><circle class="mab5jgdsw"/><path class="dcjsukb6w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:horse-riding" /></template>
