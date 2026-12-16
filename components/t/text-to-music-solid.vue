<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uhmj983qh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uhmj983qh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:text-to-music-solid" /></template>
