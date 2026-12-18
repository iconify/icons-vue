<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hjhp3wbbc.css';
import '../../css/h/hhujkfbwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="hjhp3wbbc"/><path class="hhujkfbwm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:gorm" /></template>
