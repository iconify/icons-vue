<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2zmeg6ya.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2zmeg6ya"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:droplet" /></template>
