<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/v/v36xsu3bw.css';
import '../../css/h/h6oe47bnc.css';
import '../../css/s/sbhgzgb0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="v36xsu3bw"/><path class="h6oe47bnc"/><path class="sbhgzgb0b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ethereum-classic-etc-broken" /></template>
