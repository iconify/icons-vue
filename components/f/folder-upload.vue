<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ln2rl4q1h.css';
import '../../css/i/ianaz7b0e.css';
import '../../css/w/wm9kcqk6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ln2rl4q1h"/><path class="ianaz7b0e"/><path class="wm9kcqk6p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:folder-upload" /></template>
