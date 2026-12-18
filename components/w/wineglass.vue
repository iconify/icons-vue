<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mhsq3lldt.css';
import '../../css/e/ewkgh4rbu.css';
import '../../css/a/aqijxcd5r.css';
import '../../css/e/em1nz3bor.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mhsq3lldt"/><path class="ewkgh4rbu"/><path class="aqijxcd5r"/><path class="em1nz3bor"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wineglass" /></template>
