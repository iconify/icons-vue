<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k8vyzim1f.css';
import '../../css/k/kwvav1b0n.css';
import '../../css/g/gqi_96bmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k8vyzim1f"/><rect class="kwvav1b0n"/><circle class="gqi_96bmp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chess-knight" /></template>
