<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xo-r_87oc.css';
import '../../css/h/hmg9b9qkg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="4.5" y1="3" y2="21"/><path class="xo-r_87oc"/><circle class="hmg9b9qkg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:feature-flag" /></template>
