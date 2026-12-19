<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m0kgu3iqp.css';
import '../../css/l/ly7ht1y8m.css';
import '../../css/a/a-bw1ccpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m0kgu3iqp"/><path class="ly7ht1y8m"/><path class="a-bw1ccpp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3dcube-twotone" /></template>
