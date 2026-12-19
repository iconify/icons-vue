<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-bmlktdn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-bmlktdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-3-text" /></template>
