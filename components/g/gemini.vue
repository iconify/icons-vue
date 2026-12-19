<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5cy-rbvm.css';
import '../../css/l/lhg912b7d.css';
import '../../css/s/s87yn3bbw.css';
import '../../css/t/tv99r8-bv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b5cy-rbvm"/><path class="lhg912b7d"/><path class="s87yn3bbw"/><path class="tv99r8-bv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gemini" /></template>
