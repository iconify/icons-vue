<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bn4n2ybpd.css';
import '../../css/l/lei732bka.css';
import '../../css/m/ms_2x-bgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="3" y1="5.5" y2="21"/><line x1="21" x2="21" y1="5.5" y2="21"/><path class="bn4n2ybpd"/><circle class="lei732bka"/><path class="ms_2x-bgf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:high-jump" /></template>
