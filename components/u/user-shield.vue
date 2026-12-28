<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l934-8cwg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l934-8cwg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-shield" /></template>
