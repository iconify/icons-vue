<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/isl3d6blp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="isl3d6blp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kong-logo" /></template>
