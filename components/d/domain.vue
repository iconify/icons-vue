<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r988iwzkx.css';
import '../../css/h/h0od88bnf.css';
import '../../css/t/tn4wxgbbb.css';
import '../../css/d/dkpepqimr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r988iwzkx"/><line x1="4.5" x2="19.5" y1="10.5" y2="10.5"/><path class="h0od88bnf"/><rect class="tn4wxgbbb"/><circle class="dkpepqimr"/><line x1="10" x2="17.5" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:domain" /></template>
