<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t4skuyb2d.css';
import '../../css/g/gq1jjnbrf.css';
import '../../css/b/b32-7gc-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t4skuyb2d"/><path class="gq1jjnbrf"/><path class="b32-7gc-r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:award" /></template>
