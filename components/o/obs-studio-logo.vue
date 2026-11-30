<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e1-c_fbjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e1-c_fbjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:obs-studio-logo" /></template>
