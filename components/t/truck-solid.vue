<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5cg1hbfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="p5cg1hbfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:truck-solid" /></template>
