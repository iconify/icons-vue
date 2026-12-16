<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze5-yccwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ze5-yccwy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:angry-face-in-circle" /></template>
