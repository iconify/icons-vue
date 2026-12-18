<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/olvwlccjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="olvwlccjh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy" /></template>
