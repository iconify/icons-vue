<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/emkp88yqt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="emkp88yqt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:app-window-record-solid" /></template>
