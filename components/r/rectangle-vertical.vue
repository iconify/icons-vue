<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hi73awbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hi73awbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:rectangle-vertical" /></template>
