<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e6yw1d2xa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6yw1d2xa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:unjs-logo" /></template>
