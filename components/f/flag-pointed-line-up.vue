<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/by8_7-bxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="by8_7-bxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-pointed-line-up" /></template>
