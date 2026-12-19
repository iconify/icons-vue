<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/deskhybps.css';
import '../../css/d/d6jc_y31t.css';
import '../../css/r/r7yeg6bug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="deskhybps"/><path class="d6jc_y31t"/><path class="r7yeg6bug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:danger" /></template>
