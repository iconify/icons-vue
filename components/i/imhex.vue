<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ll-1r0ssg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ll-1r0ssg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:imhex" /></template>
