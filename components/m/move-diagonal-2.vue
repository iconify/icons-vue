<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kosoj5nkg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kosoj5nkg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:move-diagonal-2" /></template>
