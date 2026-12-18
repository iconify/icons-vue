<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x76g5xb3a.css';
import '../../css/d/diidsp0xr.css';
import '../../css/g/gso7v-jci.css';
import '../../css/j/jslzt8cna.css';
import '../../css/d/dh4ssrb7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="x76g5xb3a"/><path class="diidsp0xr"/><rect class="gso7v-jci"/><circle class="jslzt8cna"/><circle class="dh4ssrb7s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:board-game" /></template>
