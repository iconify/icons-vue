<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/srlmxbc6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="srlmxbc6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-arrow-up-left-exit" /></template>
