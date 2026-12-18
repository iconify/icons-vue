<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r74nz77gr.css';
import '../../css/k/ku38ttbry.css';
import '../../css/v/vv2qjhbkv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="r74nz77gr"/><line x1="4" x2="20" y1="8.25" y2="8.25"/><line x1="7.5" x2="10" y1="5.5" y2="5.5"/><circle class="ku38ttbry"/><line x1="9" x2="15" y1="11.25" y2="11.25"/><path class="vv2qjhbkv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dishwasher" /></template>
