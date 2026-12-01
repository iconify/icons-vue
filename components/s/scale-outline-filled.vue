<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6j1tob4w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6j1tob4w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:scale-outline-filled" /></template>
