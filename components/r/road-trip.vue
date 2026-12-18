<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yebejq5bx.css';
import '../../css/e/ec_xsy4gs.css';
import '../../css/b/bf9hqaclw.css';
import '../../css/v/vw8rkwz3m.css';
import '../../css/s/slpj-zard.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yebejq5bx"/><line x1="9" x2="15" y1="18" y2="18"/><circle class="ec_xsy4gs"/><circle class="bf9hqaclw"/><line x1="5.5" x2="17.75" y1="13.5" y2="13.5"/><line x1="11.5" x2="11.5" y1="10" y2="13.5"/><rect class="vw8rkwz3m"/><path class="slpj-zard"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:road-trip" /></template>
