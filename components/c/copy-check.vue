<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5eexusdz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5eexusdz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:copy-check" /></template>
