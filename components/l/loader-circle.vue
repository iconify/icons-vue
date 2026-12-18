<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u23wp2bof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u23wp2bof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:loader-circle" /></template>
