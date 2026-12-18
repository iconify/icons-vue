<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g828vzbqg.css';
import '../../css/m/m-6mle2pf.css';
import '../../css/t/tgh8olmse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="g828vzbqg"/><line x1="12" x2="12" y1="7.25" y2="16.5"/><line x1="7.5" x2="16.5" y1="9" y2="9"/><path class="m-6mle2pf"/><line x1="7.5" x2="5.75" y1="9" y2="15.5"/><line x1="16.5" x2="18.25" y1="9" y2="15.5"/><path class="tgh8olmse"/><line x1="10.5" x2="9.75" y1="18.5" y2="21.25"/><line x1="13.5" x2="14.25" y1="18.5" y2="21.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skeleton" /></template>
