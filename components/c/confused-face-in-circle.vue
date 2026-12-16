<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h25og7b0w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="h25og7b0w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:confused-face-in-circle" /></template>
