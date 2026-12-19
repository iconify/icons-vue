<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vuonzkreg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vuonzkreg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-down-left-up-right" /></template>
