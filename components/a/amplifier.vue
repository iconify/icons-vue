<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iao0ktbpv.css';
import '../../css/w/w0r4-bbrd.css';
import '../../css/q/q9xdrgbgi.css';
import '../../css/t/t5ozjzbir.css';
import '../../css/c/cbje69b4d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="iao0ktbpv"/><circle class="w0r4-bbrd"/><circle class="q9xdrgbgi"/><line x1="14.5" x2="16.5" y1="6" y2="6"/><rect class="t5ozjzbir"/><circle class="cbje69b4d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:amplifier" /></template>
