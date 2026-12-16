<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y8kej1bzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y8kej1bzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:moon" /></template>
