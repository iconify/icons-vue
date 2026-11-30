<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fi4fz3eol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fi4fz3eol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:devpost-logo" /></template>
