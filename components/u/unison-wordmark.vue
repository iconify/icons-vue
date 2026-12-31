<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr6z41mrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="zr6z41mrt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:unison-wordmark" /></template>
