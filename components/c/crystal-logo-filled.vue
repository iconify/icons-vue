<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zievmpbpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zievmpbpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:crystal-logo-filled" /></template>
