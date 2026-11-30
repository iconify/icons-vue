<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nerqirbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nerqirbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rescript-logo" /></template>
