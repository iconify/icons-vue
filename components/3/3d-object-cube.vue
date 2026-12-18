<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1gucnqir.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1gucnqir"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:3d-object-cube" /></template>
