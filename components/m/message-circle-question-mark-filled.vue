<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ob2jx3fmr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ob2jx3fmr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:message-circle-question-mark-filled" /></template>
