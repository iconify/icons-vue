<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m1279mqav.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="m1279mqav"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-6" /></template>
