<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mu5l4ob3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mu5l4ob3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-quote-solid" /></template>
