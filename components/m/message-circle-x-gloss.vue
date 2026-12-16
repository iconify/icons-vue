<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nphrf1bol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nphrf1bol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-x-gloss" /></template>
