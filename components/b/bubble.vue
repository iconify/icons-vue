<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/c/cmwtnccrj.css';
import '../../css/i/ipdd0ybmi.css';
import '../../css/c/cyjaq5b3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="cmwtnccrj"/><path class="ipdd0ybmi"/><path class="cyjaq5b3m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bubble" /></template>
