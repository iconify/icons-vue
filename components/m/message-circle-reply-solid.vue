<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/toyoribzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="toyoribzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-reply-solid" /></template>
