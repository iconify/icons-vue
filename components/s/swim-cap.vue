<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v3cy_rbgs.css';
import '../../css/d/dxebddcvd.css';
import '../../css/j/jdeagc59s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v3cy_rbgs"/><rect class="dxebddcvd"/><rect class="jdeagc59s"/><line x1="10.75" x2="13.25" y1="11.5" y2="11.5"/><line x1="4.32" x2="6.75" y1="11.5" y2="11.5"/><line x1="17.25" x2="19.68" y1="11.5" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:swim-cap" /></template>
