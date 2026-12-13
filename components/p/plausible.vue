<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dx44yc1rl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="dx44yc1rl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:plausible" /></template>
