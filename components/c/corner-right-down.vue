<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y240fbpmw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y240fbpmw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-right-down" /></template>
