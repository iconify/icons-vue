<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z8gfbdbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z8gfbdbdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-exclamation-mark" /></template>
