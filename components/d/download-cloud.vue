<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mfx1ci0kg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mfx1ci0kg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:download-cloud" /></template>
