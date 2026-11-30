<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrfb0acpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vrfb0acpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:wordpress" /></template>
