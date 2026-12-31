<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luez1ttbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="luez1ttbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:paraview" /></template>
