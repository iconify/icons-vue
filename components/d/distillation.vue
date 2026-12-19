<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ecc5_tbrx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ecc5_tbrx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:distillation" /></template>
