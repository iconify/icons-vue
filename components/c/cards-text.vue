<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vzj65qxjg.css';
import '../../css/y/yx-m5ccfb.css';
import '../../css/z/zmz0yw5aw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vzj65qxjg"/><path class="yx-m5ccfb"/><path class="zmz0yw5aw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cards-text" /></template>
