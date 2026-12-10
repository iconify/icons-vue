<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k9lwhcbmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k9lwhcbmx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:uniform-distribution" /></template>
