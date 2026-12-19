<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mn6z0gboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mn6z0gboq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-circle" /></template>
