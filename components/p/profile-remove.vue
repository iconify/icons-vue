<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ukiqnejlh.css';
import '../../css/j/jzndzkbjz.css';
import '../../css/n/nowwtabic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ukiqnejlh"/><path class="jzndzkbjz"/><path class="nowwtabic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-remove" /></template>
