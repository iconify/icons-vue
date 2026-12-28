<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yw-9r2b1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="yw-9r2b1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:grav" /></template>
