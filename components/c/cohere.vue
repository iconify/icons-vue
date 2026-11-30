<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rrqj55bdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="rrqj55bdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:cohere" /></template>
