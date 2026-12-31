<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hrehj9b1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="hrehj9b1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:paraview-wordmark" /></template>
