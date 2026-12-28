<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/liypngscv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="liypngscv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:hand-grab" /></template>
