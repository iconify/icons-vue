<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rczxry22r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="rczxry22r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:flush-left-text" /></template>
