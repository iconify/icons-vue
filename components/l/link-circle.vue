<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g5w9pf8li.css';
import '../../css/m/mbz44zb2i.css';
import '../../css/e/ey-iqibqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g5w9pf8li"/><path class="mbz44zb2i"/><path class="ey-iqibqg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:link-circle" /></template>
