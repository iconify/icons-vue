<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/v/vf6begccg.css';
import '../../css/m/ms63jubmt.css';
import '../../css/p/pzx51acgb.css';
import '../../css/g/gju0utrqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="vf6begccg"/><path class="ms63jubmt"/><path class="pzx51acgb"/><path class="gju0utrqr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bill" /></template>
