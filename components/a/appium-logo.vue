<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ck-y_tbjx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ck-y_tbjx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:appium-logo" /></template>
