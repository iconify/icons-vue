<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oasw2wcli.css';
import '../../css/v/vk_bfgfrb.css';
import '../../css/x/x5plufbpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oasw2wcli"/><line x1="12" x2="12" y1="8.5" y2="11"/><path class="vk_bfgfrb"/><rect class="x5plufbpg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kitchen-scale" /></template>
