<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/od7mh6bpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="od7mh6bpm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:cilium" /></template>
