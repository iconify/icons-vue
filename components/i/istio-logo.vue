<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcd4_tbjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jcd4_tbjh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:istio-logo" /></template>
