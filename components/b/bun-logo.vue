<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uys38-bdp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uys38-bdp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bun-logo" /></template>
