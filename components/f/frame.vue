<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gt38f2q5p.css';
import '../../css/r/rqzj68byi.css';
import '../../css/p/pxyheqb6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gt38f2q5p"/><path class="rqzj68byi"/><path class="pxyheqb6v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:frame" /></template>
