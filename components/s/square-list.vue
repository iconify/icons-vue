<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/anor4ibag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="anor4ibag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-list" /></template>
