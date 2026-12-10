<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c9drnfdbj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="c9drnfdbj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:accordion-thin" /></template>
