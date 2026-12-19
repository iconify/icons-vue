<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ln1sp2btn.css';
import '../../css/q/q2rfthrts.css';
import '../../css/e/ezb70ab4l.css';
import '../../css/c/ckaa0qb3t.css';
import '../../css/z/z-tmt_byv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ln1sp2btn"/><path class="q2rfthrts"/><path class="ezb70ab4l"/><path class="ckaa0qb3t"/><path class="z-tmt_byv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-circle-broken" /></template>
