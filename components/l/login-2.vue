<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gp7nbsbue.css';
import '../../css/f/f38mjgjfs.css';
import '../../css/y/yihfpg70c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gp7nbsbue"/><path class="f38mjgjfs"/><path class="yihfpg70c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:login-2" /></template>
