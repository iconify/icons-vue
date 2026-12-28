<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wx93awbad.css';
import '../../css/j/j9cq07bii.css';
import '../../css/d/dfqtc1n2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="wx93awbad"/><path class="j9cq07bii"/><path class="dfqtc1n2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:bf-4x3" /></template>
