<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ycw0caczp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ycw0caczp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle-small" /></template>
