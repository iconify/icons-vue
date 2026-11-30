<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fu_a02mec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fu_a02mec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:tooth" /></template>
