<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rgwlzie0l.css';
import '../../css/a/aonx9cckk.css';
import '../../css/n/npb7lyb3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rgwlzie0l"/><path class="aonx9cckk"/><path class="npb7lyb3d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:apple" /></template>
