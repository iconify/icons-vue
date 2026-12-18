<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ky7e17b2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ky7e17b2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:circle" /></template>
