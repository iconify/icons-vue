<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gak_orf9g.css';
import '../../css/w/wvshffb1c.css';
import '../../css/q/qinp7gpoh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="gak_orf9g"/><path class="wvshffb1c"/><path class="qinp7gpoh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:snail" /></template>
