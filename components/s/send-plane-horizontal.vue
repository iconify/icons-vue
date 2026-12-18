<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gc7iakb1c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gc7iakb1c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:send-plane-horizontal" /></template>
