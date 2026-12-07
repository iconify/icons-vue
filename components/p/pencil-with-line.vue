<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2y5ulbap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="f2y5ulbap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pencil-with-line" /></template>
