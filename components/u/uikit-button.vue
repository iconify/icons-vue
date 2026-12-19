<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qjz3a5bqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qjz3a5bqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-button" /></template>
