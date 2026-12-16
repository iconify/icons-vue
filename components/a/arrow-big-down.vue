<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vknskwb9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vknskwb9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:arrow-big-down" /></template>
