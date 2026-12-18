<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lu0oiccpb.css';
import '../../css/g/g_7acsbha.css';
import '../../css/n/n_dhjnb2g.css';
import '../../css/n/namedcckn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lu0oiccpb"/><circle class="g_7acsbha"/><circle class="n_dhjnb2g"/><circle class="namedcckn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bass-clef" /></template>
