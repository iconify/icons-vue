<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wne2wwbln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wne2wwbln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lit-logo" /></template>
