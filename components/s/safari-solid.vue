<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zaz88gu_e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zaz88gu_e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:safari-solid" /></template>
