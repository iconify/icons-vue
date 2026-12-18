<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w2xvarblk.css';
import '../../css/i/i4fsguqcd.css';
import '../../css/e/e3jrpbb0k.css';
import '../../css/z/zfpylgbcs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w2xvarblk"/><path class="i4fsguqcd"/><path class="e3jrpbb0k"/><path class="zfpylgbcs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:avatar-remove" /></template>
