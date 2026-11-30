<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uxv09gb0w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uxv09gb0w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloudsmith-logo" /></template>
