<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_sq-m28l.css';
import '../../css/p/pc60mpb-p.css';
import '../../css/e/e8xzpy16i.css';
import '../../css/w/wx07gjntp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_sq-m28l"/><path class="pc60mpb-p"/><path class="e8xzpy16i"/><path class="wx07gjntp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:smart-home" /></template>
