<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/duzhf75us.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="duzhf75us"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:screen-awareness-solid" /></template>
