<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q6y_vcbud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q6y_vcbud"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:circle" /></template>
