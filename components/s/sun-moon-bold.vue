<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pmh7xdwgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pmh7xdwgj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sun-moon-bold" /></template>
