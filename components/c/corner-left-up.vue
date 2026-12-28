<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbn1perpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbn1perpz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-left-up" /></template>
