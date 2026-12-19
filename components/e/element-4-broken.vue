<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i_36pd0rb.css';
import '../../css/i/irbr_wb2n.css';
import '../../css/h/h4ffetwes.css';
import '../../css/p/pvc365bsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i_36pd0rb"/><path class="irbr_wb2n"/><path class="h4ffetwes"/><path class="pvc365bsz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:element-4-broken" /></template>
