<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/raa67kbpy.css';
import '../../css/o/o8t-r2gha.css';
import '../../css/l/lgpc70bvo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="raa67kbpy"/><path class="o8t-r2gha"/><path class="lgpc70bvo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:paraview" /></template>
