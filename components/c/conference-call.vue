<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yq30cdbdz.css';
import '../../css/n/nrzdpybei.css';
import '../../css/v/vp7qfcbub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yq30cdbdz"/><circle class="nrzdpybei"/><path class="vp7qfcbub"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:conference-call" /></template>
