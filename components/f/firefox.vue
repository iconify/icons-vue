<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lt20cnbam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="lt20cnbam"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:firefox" /></template>
