<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i9yc44s7t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i9yc44s7t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:skip-forward" /></template>
