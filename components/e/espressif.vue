<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z4y1bbc0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="z4y1bbc0i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:espressif" /></template>
