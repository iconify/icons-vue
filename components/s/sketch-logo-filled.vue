<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tf1-wrv5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tf1-wrv5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sketch-logo-filled" /></template>
