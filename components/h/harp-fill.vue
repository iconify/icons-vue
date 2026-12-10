<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/udp9rubre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="udp9rubre"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:harp-fill" /></template>
