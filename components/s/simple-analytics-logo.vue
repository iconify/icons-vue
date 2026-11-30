<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vq6mwfryv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vq6mwfryv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:simple-analytics-logo" /></template>
