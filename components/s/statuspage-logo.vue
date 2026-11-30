<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-8lzobqa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-8lzobqa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:statuspage-logo" /></template>
