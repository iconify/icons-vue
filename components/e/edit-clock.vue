<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pxw-9lbpo.css';
import '../../css/v/vvc-0gm3n.css';
import '../../css/a/am7e-zb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pxw-9lbpo"/><line x1="5" x2="8" y1="15.5" y2="18.5"/><line x1="14.75" x2="17.75" y1="5.75" y2="8.75"/><path class="vvc-0gm3n"/><path class="am7e-zb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:edit-clock" /></template>
