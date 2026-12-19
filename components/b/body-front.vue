<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cee7avbwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cee7avbwy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:body-front" /></template>
