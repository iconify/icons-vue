<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n96f2ubcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n96f2ubcr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-swoosh" /></template>
