<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bz4c8lbai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bz4c8lbai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wind-snow" /></template>
