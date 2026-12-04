<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g0tkmub1a.css';
import '../../css/q/qeo54vioc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="g0tkmub1a"/><path class="qeo54vioc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:googleanalytics" /></template>
