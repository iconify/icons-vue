<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zwsighbpn.css';
import '../../css/c/c_c8skher.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zwsighbpn"/><line x1="12" x2="12" y1="9.75" y2="18.5"/><path class="c_c8skher"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flour" /></template>
