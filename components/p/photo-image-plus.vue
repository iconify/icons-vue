<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1wb6llit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1wb6llit"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-plus" /></template>
