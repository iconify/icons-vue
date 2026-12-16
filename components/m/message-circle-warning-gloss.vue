<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xo--2bc7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xo--2bc7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-warning-gloss" /></template>
