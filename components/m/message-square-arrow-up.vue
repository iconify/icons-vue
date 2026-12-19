<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ifprwubun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ifprwubun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-arrow-up" /></template>
