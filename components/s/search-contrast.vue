<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yw46kabsy.css';
import '../../css/u/u2x69wb5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yw46kabsy"/><path class="u2x69wb5f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-contrast" /></template>
