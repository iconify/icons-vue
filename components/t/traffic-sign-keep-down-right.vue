<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mtydhcczr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtydhcczr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-keep-down-right" /></template>
