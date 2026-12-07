<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ld0u3ybja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ld0u3ybja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:developmentcontainers" /></template>
