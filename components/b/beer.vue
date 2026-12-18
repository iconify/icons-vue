<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gx6a8vqll.css';
import '../../css/y/y2hrmbc6a.css';
import '../../css/g/g4o02hbmf.css';
import '../../css/w/wflm7cb-d.css';
import '../../css/d/d5nhlbcuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gx6a8vqll"/><path class="y2hrmbc6a"/><path class="g4o02hbmf"/><path class="wflm7cb-d"/><path class="d5nhlbcuy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:beer" /></template>
