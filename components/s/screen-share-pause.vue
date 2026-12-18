<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bnurv_b2n.css';
import '../../css/q/qmb3s7jkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bnurv_b2n"/><line x1="12" x2="12" y1="13" y2="7"/><path class="qmb3s7jkz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:screen-share-pause" /></template>
