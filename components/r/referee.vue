<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s6pc3jbjo.css';
import '../../css/m/mwq0_bc8m.css';
import '../../css/p/p25ix82qq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="s6pc3jbjo"/><path class="mwq0_bc8m"/><rect class="p25ix82qq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:referee" /></template>
