<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kh4t9befo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kh4t9befo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-question" /></template>
