<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/db52zub_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="db52zub_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hyprland-logo" /></template>
