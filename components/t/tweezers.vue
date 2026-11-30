<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwyb0bbdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwyb0bbdc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:tweezers" /></template>
