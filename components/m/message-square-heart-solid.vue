<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/psrxwqk1y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="psrxwqk1y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-heart-solid" /></template>
