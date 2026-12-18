<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/frwdkobsp.css';
import '../../css/d/dm9s0mvfb.css';
import '../../css/w/w5gt54b4h.css';
import '../../css/s/sdt--dfij.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="frwdkobsp"/><circle class="dm9s0mvfb"/><path class="w5gt54b4h"/><line x1="15.5" x2="15.5" y1="11" y2="7.5"/><circle class="sdt--dfij"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tractor" /></template>
