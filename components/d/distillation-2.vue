<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n49pt-b8p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n49pt-b8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:distillation-2" /></template>
