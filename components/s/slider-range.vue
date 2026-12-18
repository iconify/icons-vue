<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bij3zcbco.css';
import '../../css/x/xfgecdbpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="5" y1="12" y2="12"/><circle class="bij3zcbco"/><line x1="10" x2="14" y1="12" y2="12"/><circle class="xfgecdbpk"/><line x1="19" x2="21" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:slider-range" /></template>
