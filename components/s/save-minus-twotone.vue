<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vdfn3ibgu.css';
import '../../css/z/zx33ln8of.css';
import '../../css/s/s1rj_kbwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vdfn3ibgu"/><path class="zx33ln8of"/><path class="s1rj_kbwk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:save-minus-twotone" /></template>
