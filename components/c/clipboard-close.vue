<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vg29k98fi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vg29k98fi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clipboard-close" /></template>
