<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/czhnbl-cb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="czhnbl-cb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-play" /></template>
