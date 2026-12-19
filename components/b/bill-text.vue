<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qiuslpb8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qiuslpb8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bill-text" /></template>
