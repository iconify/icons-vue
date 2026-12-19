<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/heeb9jb5f.css';
import '../../css/l/lwbbgjbrd.css';
import '../../css/y/y-tpoebrc.css';
import '../../css/w/w7ni_rbnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="heeb9jb5f"/><path class="lwbbgjbrd"/><path class="y-tpoebrc"/><path class="w7ni_rbnw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:scissor" /></template>
