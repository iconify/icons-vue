<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tfkvcwbgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tfkvcwbgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:loader-180" /></template>
