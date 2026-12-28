<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tm89vymzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tm89vymzm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-arrow-up-right-exit" /></template>
