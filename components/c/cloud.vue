<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjv8fkbyk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mjv8fkbyk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:cloud" /></template>
