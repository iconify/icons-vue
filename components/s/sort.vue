<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-vz0uzbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-vz0uzbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="struq:sort" /></template>
