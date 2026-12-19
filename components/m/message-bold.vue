<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8h26bcza.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8h26bcza"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-bold" /></template>
