<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1kb27bwr.css';
import '../../css/w/wghpo9zqf.css';
import '../../css/n/njqgqq38p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1kb27bwr"/><path class="wghpo9zqf"/><path class="njqgqq38p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:coins" /></template>
