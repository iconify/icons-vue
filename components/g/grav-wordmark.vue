<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gdds4ib1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="gdds4ib1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:grav-wordmark" /></template>
