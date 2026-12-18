<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u29luy42p.css';
import '../../css/f/f3kezqm4l.css';
import '../../css/w/w2wsq6bui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u29luy42p"/><path class="f3kezqm4l"/><path class="w2wsq6bui"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:percent" /></template>
