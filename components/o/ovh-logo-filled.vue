<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yegnosumm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yegnosumm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ovh-logo-filled" /></template>
