<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-s10jwfd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-s10jwfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-arrow-diagonal-flip" /></template>
