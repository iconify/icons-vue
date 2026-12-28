<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_1h7gndf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="i_1h7gndf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:judge0" /></template>
