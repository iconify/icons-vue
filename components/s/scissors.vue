<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dlbeb5b0i.css';
import '../../css/p/pfpsskb4t.css';
import '../../css/q/q2s2lqiry.css';
import '../../css/e/eyl3xxblr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dlbeb5b0i"/><path class="pfpsskb4t"/><path class="q2s2lqiry"/><path class="eyl3xxblr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:scissors" /></template>
