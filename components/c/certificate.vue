<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m0wbi7mgf.css';
import '../../css/q/q12c9-b6s.css';
import '../../css/k/kqa8k7bve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m0wbi7mgf"/><line x1="6.25" x2="15" y1="8" y2="8"/><line x1="6.25" x2="10.25" y1="11.5" y2="11.5"/><circle class="q12c9-b6s"/><path class="kqa8k7bve"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:certificate" /></template>
