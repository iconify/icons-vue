<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dw5dqkbtw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dw5dqkbtw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:consul-logo" /></template>
