<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l67x8vued.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l67x8vued"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-smile" /></template>
