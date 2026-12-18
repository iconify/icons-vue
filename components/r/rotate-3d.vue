<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spbf49b5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="spbf49b5l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:rotate-3d" /></template>
