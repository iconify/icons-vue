<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x1ucn0bvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="x1ucn0bvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:aurelia-wordmark" /></template>
