<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/j/j6t2hobtv.css';
import '../../css/l/lhib9m7ei.css';
import '../../css/m/mn29bxbha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="j6t2hobtv"/><path class="lhib9m7ei"/><path class="mn29bxbha"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-high-twotone" /></template>
