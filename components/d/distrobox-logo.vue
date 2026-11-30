<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhf9c6bvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhf9c6bvh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:distrobox-logo" /></template>
