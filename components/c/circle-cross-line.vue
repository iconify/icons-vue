<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hvuk4w5ud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hvuk4w5ud"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-cross-line" /></template>
