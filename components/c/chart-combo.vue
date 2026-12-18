<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/o/ol5rh_r3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><line x1="8.5" x2="8.5" y1="16.5" y2="13.5"/><line x1="13" x2="13" y1="16.5" y2="12"/><line x1="17.5" x2="17.5" y1="16.5" y2="10.5"/><path class="ol5rh_r3u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-combo" /></template>
