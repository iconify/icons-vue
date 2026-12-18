<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4qnnrb5s.css';
import '../../css/w/w9-y7wb_f.css';
import '../../css/t/ts333bcry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4qnnrb5s"/><path class="w9-y7wb_f"/><path class="ts333bcry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:camera-2" /></template>
