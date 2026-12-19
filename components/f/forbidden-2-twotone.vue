<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ij3mhdcrd.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/k/ktxcwbcso.css';
import '../../css/b/b4fi_4bhm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ij3mhdcrd"/><g class="n52mgrb1s"><path class="ktxcwbcso"/><path class="b4fi_4bhm"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forbidden-2-twotone" /></template>
