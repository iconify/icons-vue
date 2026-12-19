<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qc4cbj2kc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qc4cbj2kc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:multimodal" /></template>
