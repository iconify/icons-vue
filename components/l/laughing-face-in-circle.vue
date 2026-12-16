<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hazt09tsg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="hazt09tsg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:laughing-face-in-circle" /></template>
