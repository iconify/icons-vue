<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ag7so8b8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ag7so8b8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kirby-logo" /></template>
