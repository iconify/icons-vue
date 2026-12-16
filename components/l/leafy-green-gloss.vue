<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v9oldy6uq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v9oldy6uq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:leafy-green-gloss" /></template>
