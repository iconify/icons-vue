<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fa6fxlbqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="fa6fxlbqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:azureopenai" /></template>
